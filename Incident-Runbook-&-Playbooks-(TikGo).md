> All commands assume Linux with `sudo` and systemd. Replace service names/paths with your actual ones.

---

## 0) Quick Facts

**Core services**

* **Frontend** (Next.js): `/var/www/tikgo/`
* **Backend API** (Node/Express): `/var/www/backend/`

  * WebSocket: `wsServer.js :8080`, `wsServerBulk.js :8090`
* **Nginx** (reverse proxy)
* **Redis** (cache/rate-limit)
* **Cloudflare** (CDN/WAF/DNS)

**Key logs**

* Backend app: `/var/www/backend/logs/errors.log`, `ratelimit.log`
* Nginx: `/var/log/nginx/access.log`, `/var/log/nginx/error.log`
* Systemd journal: `journalctl -u <service> -e`

**Health endpoints (examples)**

* API: `GET /healthz` → `{status: "ok"}`
* WebSocket: `GET /ws/healthz` → `{ws_ok: true}`
* Redis: `redis-cli PING` → `PONG`

**One-liners**

```bash
# Nginx sanity & reload
sudo nginx -t && sudo systemctl reload nginx

# Systemd service status/restart (example names)
sudo systemctl status tikgo-backend
sudo systemctl restart tikgo-backend

# PM2 (if used)
pm2 ls
pm2 reload all

# Tail & grep
tail -n 200 -f /var/log/nginx/error.log | grep -iE "error|timeout|upstream"
tail -n 200 -f /var/www/backend/logs/errors.log

# Redis sanity
redis-cli ping
redis-cli info stats | egrep 'keyspace_hits|keyspace_misses|expired_keys'
```

---

## 1) Incident Taxonomy & SEV

| SEV       | Impact                                                    | Examples                            | Target MTTR                 |
| --------- | --------------------------------------------------------- | ----------------------------------- | --------------------------- |
| **SEV-1** | Full outage / 5xx spike >50%                              | Homepage/API down globally          | < 30 min to restore service |
| **SEV-2** | Partial outage / region-specific / high error rate 10–50% | Proxy region fail, TikTok 429 waves | < 2 h                       |
| **SEV-3** | Degraded performance or minor feature down                | Bulk WS lag, cache miss spikes      | < 24 h                      |
| **SEV-4** | Non-urgent bugs                                           | UI glitches, copy                   | Next sprint                 |

**Roles**

* **Incident Commander (IC)**: leads, decides SEV, coordinates
* **Comms**: status page, customer update
* **Ops**: infra/app fixes
* **Observer/Scribe**: timeline & evidence

---

## 2) Standard Incident Flow

1. **Detect** (alerts/synthetics/support)
2. **Triage** (scope, SEV, blast radius)
3. **Mitigate fast** (rollback/disable path/route traffic)
4. **Communicate** (status page + pinned message in support)
5. **Fix** (root-cause, hotfix, config)
6. **Verify** (metrics back to normal)
7. **RCA** (within 48 h, with action items & owners)

**Status page template**

```
[Investigating] We are investigating increased errors for TikGo API affecting downloads. Next update in 15 minutes.
```

---

## 3) Golden Signals & Dashboards

Track at 1m granularity:

* **Availability**: 2xx/(2xx+4xx+5xx) by route & region
* **Latency**: p50/p95 TTFB for /api/* and /download/*
* **Errors**: 5xx rate, 4xx spikes (notably 403/409/429)
* **Cache**: Redis hit ratio, evictions, memory used
* **Proxy health**: upstream connect timeouts, HTTP 52x/444, TLS errors
* **WS**: connection count, message latency, dropped frames

---

# PLAYBOOKS

## P1) Full Downtime / 5xx Spike (Global)

**Symptoms**

* Synthetic checks failing globally
* 5xx surge in Nginx error log (upstream errors/timeouts)
* All regions affected

**Immediate actions (first 5–10 min)**

```bash
# 1) Confirm externally (avoid local false positive)
curl -I https://tikgo.me/healthz
curl -I https://api.tikgo.me/healthz

# 2) Nginx sanity
sudo nginx -t || { echo "Nginx bad config"; exit 1; }
sudo systemctl status nginx

# 3) Backend process
sudo systemctl status tikgo-backend || true
sudo systemctl restart tikgo-backend

# PM2 path (if used)
pm2 describe backend || true
pm2 reload backend
```

**If still failing**

* **Rollback last deploy** (frontend & backend)

  * Frontend: `git checkout <last-good> && npm run build && systemctl restart tikgo-frontend` (or your deploy script)
  * Backend: `git checkout <last-good> && pm2 reload backend` (or systemd)
* **Enable maintenance** (serve cached/static fallback):

```bash
# toggle maintenance via Nginx map or CF page rule
sudoedit /etc/nginx/conf.d/maintenance.conf
sudo nginx -t && sudo systemctl reload nginx
```

* **Cloudflare**

  * Check WAF/Firewall events
  * If origin unhealthy, consider **“Always Online”** or temporary cache rule for `/` and FAQs.

**Verification**

```bash
curl -s -o /dev/null -w "%{http_code} %{time_total}\n" https://tikgo.me/healthz
tail -n 200 /var/log/nginx/error.log | tail
```

**Comms**

* Post *Investigating* within 10 min, *Identified* when found, *Monitoring* after fix.

**Common root causes**

* Bad build/env var missing
* Redis connection refused
* Upstream TLS changes
* Exhausted file descriptors

**Follow-ups**

* Add pre-deployment smoke tests
* Add canary & automatic rollback
* Ulimit & process supervision checks

---

## P2) Proxy Chain Failures (Upstream/Region)

**Symptoms**

* Region-specific errors; e.g., EU fine, SEA failing
* Nginx: `upstream timed out`, `502/504`, `TLS handshake failed`
* Cloudflare health: origin intermittent

**Triage**

1. Identify **failing upstream pool** (`sv2`, `sv4`, etc.)
2. Check **route**: `/api/proxy-download`, `/api/douyin`, `/api/tiktok`
3. Compare **Cloudflare colo** error distribution

**Mitigation**

* **Drain failing upstream** (de-weight in Nginx upstream):

```nginx
# /etc/nginx/conf.d/upstreams.conf
upstream tikgo_proxy_pool {
    server sv2.tube5s.com max_fails=1 fail_timeout=10s weight=0; # drain
    server sv4.tube5s.com weight=2;
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

* **Switch egress IP / provider** (if IP reputation issues)
* **Increase origin timeouts** temporarily (if network jitter):

```nginx
proxy_connect_timeout 10s;
proxy_read_timeout 60s;
```

* **Force HTTP/2 or HTTP/1.1** to match upstream quirk:

```nginx
proxy_http_version 1.1;
proxy_set_header Connection "";
```

* **Bypass Cloudflare WAF** for health checks (allowlist CF ASN & Googlebot by rDNS)

**Diagnostics**

```bash
# from origin VM
curl -Iv https://sv2.tube5s.com/ping
mtr -rwz -c 100 sv2.tube5s.com
openssl s_client -connect sv2.tube5s.com:443 -servername sv2.tube5s.com </dev/null 2>/dev/null | head
```

**Verify**

* Error rate per upstream ↓
* Latency normalized in affected region

**Follow-ups**

* Add active health-checks per upstream
* Auto-drain on `5xx > threshold`
* Multi-provider egress rotation

---

## P3) TikTok Quota / Rate-Limit Waves (HTTP 429/403)

**Symptoms**

* Spikes of `429 Too Many Requests` or `403` from TikTok endpoints
* Works on VPN/other regions but fails in bursts
* Download success rate oscillates by minute

**Triage**

1. Confirm true **upstream 429/403** (not your Nginx/CF):

   * Log raw upstream code/headers (enable proxy debug for a sample window)
2. Identify patterns: IP ranges, path types (post/live/playlist), time windows

**Immediate safeguards**

* **Adaptive backoff & jitter** (server-side)

  * Exponential backoff per upstream host
* **Tighten per-IP & per-session rate-limit** (Redis leaky/bucket)

  * Lower `MAX_CONCURRENCY` and burst for `/api/tiktok*`
* **Cache-only mode** (temporary)

  * Serve from Redis/cache if present; short-circuit new fetch for X minutes
* **Degrade non-critical paths**

  * Disable **bulk** endpoint; keep single-download stable
* **User comms**: banner “High load/rate-limit; retry in a few minutes”

**Config knobs (examples)**

```bash
# env toggles
EXPORT MAX_CONCURRENCY=8
EXPORT BULK_ENABLED=false
EXPORT CACHE_ONLY_MODE=true
EXPORT RETRY_BACKOFF_MS=250,500,1000,2000
```

**Redis policies**

```bash
# Inspect buckets
redis-cli --scan --pattern rate:* | head
redis-cli ttl rate:ip:1.2.3.4
```

**Observability**

* Track **429 upstream** vs **429 app** separately
* Success rate by **content type** (post/live/playlist)
* Queue depth, wait time, drop rate

**Mitigation ladder**

1. Reduce concurrency → enable cache-only → disable bulk
2. Rotate egress IP pools (respect provider policies)
3. Region-shift (route SEA to EU temporarily if lawful & performant)

**Recovery**

* Gradually re-enable bulk & normal concurrency after 30–60 min stable metrics

**Follow-ups**

* Predictive throttling based on rolling 5–15 min error budget
* Pre-warming cache for trending links
* Clear end-user rate-limit messaging & retry-after guidance

---

## P4) WebSocket Degradation (Progress/Real-time)

**Symptoms**

* Delayed progress updates, dropped WS
* Bulk queue appears “stuck”

**Triage**

* Check WS server CPU, FD usage, and GC pauses
* Count active connections vs configured limit

**Mitigation**

```bash
# Restart only WS services
sudo systemctl restart tikgo-ws
sudo systemctl restart tikgo-ws-bulk

# Increase ulimit (permanent via systemd override)
sudo systemctl edit tikgo-ws
# [Service]
# LimitNOFILE=65535
```

* Reduce message frequency; batch progress every 500ms–1s
* Backpressure to API when WS backlog > threshold

**Verify**

* WS connect success rate ↑, average latency ↓

---

## P5) Rate-Limit Middleware / Security Filters Misfire

**Symptoms**

* Sudden surge of 403/429 from your app, not upstream
* Logs show CSRF/JWT ticket mismatches or IP blocked

**Actions**

* Validate clock skew (JWT exp), domain/path for cookies
* Check recent rules in `ipBlock.js`, `rateLimit.js`
* Temporarily relax the strictest rule; add allowlist for Googlebot by rDNS (not UA)

**Commands**

```bash
grep -i "csrf" /var/www/backend/logs/errors.log | tail
grep -i "rate" /var/www/backend/logs/ratelimit.log | tail
```

---

# 4) Post-Incident Checklist

* [ ] Incident timeline finalized (UTC+7 with absolute timestamps)
* [ ] Metrics screenshots attached (before/after)
* [ ] Root cause identified with evidence (logs/commits/config)
* [ ] Fix merged & deployed; feature flag/rollback plan in place
* [ ] Status page updated to **Resolved**
* [ ] Customer comms sent (if SEV-1/2)
* [ ] Action items created with owners & due dates

---

# 5) RCA Template (copy/paste)

**Title:** <Incident name>
**SEV:** 1/2/3
**Start–End (UTC+7):** 2025-10-22 10:14 → 10:48
**Services:** API / WS / Proxy / Frontend
**Impact:** (who/what/how long; % traffic affected)
**Detection:** (alert name / user reports / synthetic)
**Timeline:**

* 10:14 Detected 5xx > 40% (SEA)
* 10:16 IC declared SEV-2; drained `sv2` upstream
* 10:24 Error rate back < 2%
* 10:35 Monitoring stable

**Root Cause:** (precise, evidence-backed)
**Contributing Factors:** (config, missing alerts, capacity)
**What Went Well:**
**What Went Wrong:**
**Action Items:**

* A1: Add active HC and auto-drain on 5xx>5%/3m — *Owner, D-7*
* A2: Split bulk endpoint to separate pool — *Owner, D-14*
* A3: Increase Redis memory & alerts — *Owner, D-7*

---

# 6) Useful Snippets

**Nginx upstream quick switch**

```nginx
upstream tikgo_api {
  least_conn;
  server 10.0.0.11:3000 weight=0;  # drain
  server 10.0.0.12:3000 weight=2;
  keepalive 64;
}
```

**Systemd override**

```bash
sudo systemctl edit tikgo-backend
# [Service]
# Restart=always
# RestartSec=3
# LimitNOFILE=65535
sudo systemctl daemon-reload
sudo systemctl restart tikgo-backend
```

**Synthetic probe (bash)**

```bash
for url in https://tikgo.me/healthz https://api.tikgo.me/healthz; do
  printf "$url -> "
  curl -sS -m 5 -o /dev/null -w "%{http_code} %{time_total}s\n" "$url"
done
```

---

# 7) Contacts & Escalation Matrix (fill in)

| Role         | Name | Contact | Hours |
| ------------ | ---- | ------- | ----- |
| IC Primary   |      |         |       |
| IC Secondary |      |         |       |
| Ops          |      |         |       |
| Backend      |      |         |       |
| Infra/CF     |      |         |       |
| Comms        |      |         |       |

---

*End of document*
