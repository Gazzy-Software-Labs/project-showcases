# GeoCheck

**See how your website responds from other countries: one click checks reachability, speed, redirects and SSL through real proxy locations in each country.**

GeoCheck is a small, self-hosted web app. Paste an address and it requests the page once through each proxy location and once directly from its own server. You get a score card ("Reachable from 9 of 10 locations"), timings per location, where redirects lead, which CDN edge answered, when the certificate expires, and whether a bot-protection layer blocked the request. Results get a shareable link that nobody can guess.

It is built with FastAPI and a framework-free JavaScript front end. It stores data in SQLite, ships as a hardened Docker image, and deploys to Railway with a single volume.

> **Showcase.** The source code is private. This page covers what the product does, how it is built and how it was tested. A live walkthrough and code access are available to prospective clients on request: [gazzylabs@gmail.com](mailto:gazzylabs@gmail.com).

---

## Skills demonstrated

| Area | What this project shows |
|---|---|
| **Backend API** | FastAPI service with a public tester and an authenticated admin dashboard, SQLite storage, CSV import and export |
| **HTTP & networking internals** | Requests through HTTP CONNECT and SOCKS5 proxies, DNS/connect/TLS/first-byte timing, redirect chains, certificate checks, CDN and bot-protection detection |
| **Security** | Blocking of private and internal addresses (SSRF), encrypted proxy credentials, sign-in lockout, per-visitor rate limits, unguessable result links, log redaction |
| **Cost control** | A bandwidth guard that reserves budget per request and stops before the proxy plan's allowance is at risk |
| **Delivery** | Hardened Docker image, Railway deploy with a volume, 89 automated tests with all network traffic mocked |

## The problem it solves

A site can look fine from your desk and still fail for visitors elsewhere. Geo-redirects send people to the wrong page, a CDN edge serves a stale or different certificate, a WAF blocks a whole region, or one country is simply slow. Commercial monitoring suites are overkill for "does my site work from the UK and Germany right now?". GeoCheck answers that question on demand. It uses a [Webshare](https://www.webshare.io/) proxy plan, guards the plan's bandwidth allowance, and never runs anything on a schedule.

## Screenshots

![GeoCheck results page on desktop: 10 of 10 locations reachable, with median, fastest and slowest response times, the CDN, and the certificate expiry](screenshots/results-desktop.png)

<p align="center">
  <img src="screenshots/home-mobile.png" width="260" alt="GeoCheck home page on a phone: address box and location chips">
  &nbsp;&nbsp;
  <img src="screenshots/results-mobile.png" width="260" alt="GeoCheck results on a phone: 10 of 10 locations reachable, with the summary and per-location rows">
</p>

*Top: results on desktop. Bottom: the home page and results on a phone. The results screenshots come from a local run with sample network responses for `example.com`; the timings are illustrative, not measurements.*

## Features

### Public tester (`/`, no sign-in)

- **One address box.** Bare domains get `https://` and a trailing `/` added automatically (`normalize_url`).
- **Choose locations by country.** The chips list only countries that have a verified, working proxy. Visitors never see or pick individual proxies.
- **Score card.** Shows how many locations could reach the page, with the median, fastest and slowest response times, the CDN ("Served by Vercel"), certificate expiry and the no-proxy baseline.
- **Per-location detail.** Each location shows its HTTP status, response time, CDN edge (Cloudflare, Vercel, CloudFront, Fastly or the `Server` header), final URL after redirects, and selected response headers. Rows can be sorted by location or by speed.
- **Timing steps** for the final request: DNS, connect, TLS handshake and first byte.
- **SSL certificate** details from every location: issuer, expiry and TLS version. The summary warns when the certificate expires within 14 days and notes when locations receive different certificates.
- **No-proxy baseline.** One extra request goes straight from the GeoCheck server. It uses no proxy bandwidth and does not count towards the score. On Railway it is labelled with the server's region.
- **Bot-protection detection.** A refusal by Cloudflare, Vercel Firewall, AWS WAF, Akamai, Sucuri, DataDome, Imperva or DDoS-Guard is labelled "Bot protection" rather than a plain error. GeoCheck reports it and never tries to evade it.
- **Shareable result links** (`/#/r/<code>`). Each link carries a random 16-character code and shows only that one page's latest results.
- **Installable on phones.** The app has a web manifest and icons, so it can be added to the home screen. It also has light and dark themes and a `/` keyboard shortcut that focuses the address box.

### Admin dashboard (`/admin`, HTTP Basic sign-in)

- **Proxy locations.** A table of every proxy with its verified exit IP and country, latency, and when it was last checked. Each proxy has its own "Check" button and on/off switch, and "Check all proxies" verifies every one. Verification makes one small GET to Cloudflare's `/cdn-cgi/trace` through the proxy.
- **Webshare sync.** With `WEBSHARE_API_KEY` set, GeoCheck reads the plan, its proxies, the plan credentials and bandwidth usage from Webshare's REST API using GET requests only. It syncs at startup, when you click **Sync from Webshare**, and before a test when the usage reading is more than 6 hours old. Snapshot import and CSV import are also supported (see below).
- **Usage and limits.** Shows usage as reported by Webshare next to GeoCheck's own estimate, with the monthly ceiling, the daily cap and a manual "MB used" entry.
- **History and CSV export.** The CSV export guards against spreadsheet formula injection.
- **Settings.** Manage websites, the plan's proxy credentials (stored encrypted), and individual proxies added by hand or from a CSV file.
- **Admin tests** are exempt from the hourly limit and never create a public result link.

### What is *not* there, on purpose

There are no schedules, background monitors or keep-alive traffic. Every request starts from a click, apart from the Webshare API sync described above.

## Architecture

```mermaid
flowchart LR
    V["Visitor browser<br/>(public page /)"] -->|"POST /api/test<br/>GET /api/public/*"| API
    A["Admin browser<br/>(/admin, Basic auth)"] -->|"/api/* (authenticated)"| API

    subgraph S["GeoCheck server (FastAPI, 1 uvicorn worker)"]
        API["main.py<br/>routes, auth, lockout,<br/>rate limit, security headers"]
        BUD["budget.py<br/>bandwidth guard"]
        CHK["checks.py<br/>sequential batch worker"]
        TR["transport.py<br/>DNS vetting, capped HTTP/TLS"]
        WS["webshare.py<br/>read-only API sync"]
        INV["inventory.py<br/>atomic snapshot import"]
        RED["redact.py<br/>log redaction filter"]
        DB[("SQLite<br/>DATA_DIR/geocheck.sqlite3<br/>credentials Fernet-encrypted")]
        API --> BUD
        API --> CHK
        CHK --> TR
        API --> WS --> INV --> DB
        API --> INV
        API --> DB
        CHK --> DB
        RED -. "filters all log output" .- API
    end

    TR -->|"HTTP CONNECT / SOCKS5<br/>to the vetted IP"| P["Webshare proxies<br/>(one per location)"]
    P --> T["Target website"]
    TR -->|"direct baseline<br/>(no proxy)"| T
    WS -->|"GET only"| WAPI["Webshare REST API"]
```

**How a test runs:**

1. `POST /api/test` normalizes and validates the URL. Public visitors pass a per-address hourly limit; admin credentials, if sent, must be correct.
2. `start_run` takes a global worker lock, so only one test runs at a time. It picks up to 10 working proxies and reserves bandwidth for each request. If the reservation would exceed the budget, it refuses with HTTP 429.
3. A background task runs the checks one after another: the direct baseline first, then each proxy. Each check sends `HEAD`, falls back to a single capped `GET` only when the server answers 405 or 501, and follows redirects hop by hop. Every hop is revalidated and needs a fresh bandwidth reservation.
4. The browser polls the results every 2 seconds while a test is running. Public results come from `GET /api/public/results/{code}`, which returns a fixed allow-list of fields.

## Security and privacy

Each item below is implemented in the code and most are covered by tests (`tests/`).

| Area | What GeoCheck does |
|---|---|
| **Admin authentication** | HTTP Basic on `/admin` and every admin API. Username and password are compared in constant time (`hmac.compare_digest`). The app refuses to start without an `ADMIN_PASSWORD` of at least 12 characters. |
| **Brute-force lockout** | After 10 wrong passwords from one address within 15 minutes, that address gets HTTP 429 with `Retry-After`. A wrong password sent to the public `/api/test` counts towards the same lockout, so that endpoint cannot be used to guess the password. The lockout table is bounded and never evicts an address that is currently locked. |
| **Public rate limit** | `PUBLIC_TESTS_PER_HOUR` tests per visitor address (default 10). A test that fails to start is not counted. |
| **Result links** | `secrets.token_urlsafe(12)` produces a 16-character code with 96 bits of randomness. Links cannot be listed, a results page never reveals other tested pages of the same host, and tests run from `/admin` create no link. |
| **Data exposed publicly** | Public results include status, timing, certificate, redirects, the CDN edge and the site's own response headers. They **never** include proxy hosts, ports, labels, exit IPs, credentials or byte counts (`PUBLIC_RESULT_FIELDS`). |
| **Secrets at rest** | Proxy credentials are encrypted with Fernet using `DATA_ENCRYPTION_KEY`. A key is never generated silently. The app refuses to start with a key that does not match the database, which leaves the encrypted data untouched. Credentials are never returned to the browser, and proxy hosts are masked in admin responses. |
| **Log redaction** | Every log record passes through a filter. It masks the values of secret environment variables, any registered runtime secret (proxy passwords, the Webshare key), `user:pass@` in URLs, `Authorization` and `Proxy-Authorization` headers, and `password=` values, including inside tracebacks. |
| **SSRF and DNS rebinding** | Only `http`/`https` on ports 80 and 443 are accepted, URLs with embedded credentials are refused, and `.local`, `.internal`, `.lan`, `.home` and `.localhost` names are blocked. *Every* resolved address must be public: private, loopback, link-local (including 169.254.169.254), reserved, multicast and NAT64/6to4/Teredo addresses all block the target. The connection goes to the vetted numeric IP, while TLS still verifies the certificate against the original hostname. Redirect targets are revalidated before they are requested. |
| **Response limits** | At most 64 KiB is read per response, headers included. Body samples are capped at 2 KiB and requests time out after 8 seconds. |
| **Browser hardening** | A strict Content-Security-Policy (`default-src 'self'`, no inline scripts, `frame-ancestors 'none'`). Also `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, a restrictive `Permissions-Policy`, `Cache-Control: no-store`, and HSTS over HTTPS. Cross-origin `POST`/`PUT`/`PATCH`/`DELETE` requests are rejected with HTTP 403. The OpenAPI and docs endpoints are disabled. |
| **Container** | The app runs as UID 10001. On Railway the entrypoint starts as root only to take ownership of the mounted volume, then drops privileges. The Compose file adds a read-only root filesystem, `cap_drop: ALL` and `no-new-privileges`, and binds to `127.0.0.1` only. |
| **Health checks** | `/health` and `/healthz` are public and return only `{"status":"ok"}`. |

See `SECURITY.md` for the public-versus-admin endpoint split and the safeguards on the direct baseline.

## Bandwidth guard

Webshare plans come with a bandwidth allowance. GeoCheck keeps well inside it:

- Every attempted request reserves **80 KiB** of budget, including failed requests and each redirect hop. Responses are hard-capped at 64 KiB, so the real cost is lower. The direct baseline is free and is not counted.
- Testing stops at whichever comes first: the **monthly ceiling** (`MONTHLY_CEILING_PERCENT` of the allowance, 70% by default, optionally capped by `MONTHLY_CEILING_BYTES`) or the **daily cap** (`DAILY_LIMIT_BYTES`).
- The guard adds Webshare's reported usage to GeoCheck's own estimates from 6 hours before that reading onwards. Recent requests may therefore be counted twice, but they are never missed.
- Testing pauses when no usage reading exists, when the billing period has ended, or when the reading is older than `PROVIDER_STALE_LIMIT_HOURS` (168 hours by default). A reading older than 24 hours is labelled stale, and testing continues on the conservative sum.
- If Webshare reports more usage than GeoCheck could have caused, a warning says the proxies are also used elsewhere. The ceiling still applies, because Webshare's figure already includes that use.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic v2 |
| HTTP checks | Standard library `http.client` + `ssl` with a custom byte-capped socket; PySocks for SOCKS5 |
| Storage | SQLite (WAL mode); `cryptography` (Fernet) for credentials |
| Front end | Plain HTML/CSS/JavaScript (no framework, no build step), web app manifest |
| Proxy provider | Webshare (REST API, GET only), or snapshot or CSV import |
| Packaging | Docker (`python:3.12-slim`), Docker Compose, Railway (`railway.json`) |
| Tests | pytest, httpx / FastAPI `TestClient` |

## Testing

The suite needs no network, credentials or proxy traffic. DNS, sockets and the Webshare API are mocked, and `tests/conftest.py` creates a throwaway key, password and data directory.

**Last measured run** (Python 3.13.12, pytest 9.2.0, Windows 11): **89 passed, 7 subtests passed, 0 failed**, in about 31 s, with 2 deprecation warnings from third-party packages.

| File | Covers |
|---|---|
| `tests/test_features.py` | Auth and lockout, public versus admin data, rate limiting, result links, imports and Webshare sync, the bandwidth guard, redirects, HEAD-to-GET fallback, TLS/DNS/bot-protection classification, the direct baseline, log redaction, CSV formula escaping, security headers |
| `tests/test_guardrails.py` | Encrypted import identity, fail-closed budget, key handling across restarts and wrong-key refusal, mixed-DNS and internal-address blocking, HTTP CONNECT and SOCKS5 routing, release of the sequential worker lock |
| `tests/test_smoke.py` | Basic auth, credential encryption, private-target rejection, cross-origin write rejection |

## Known limitations

- **Single instance only.** The worker lock, login lockout and public rate limit are kept in memory. They reset on restart and are not shared between workers or replicas.
- **Client IP trust.** Uvicorn runs with `--proxy-headers --forwarded-allow-ips "*"`, so the per-address lockout and rate limit rely on the platform edge (for example Railway) setting `X-Forwarded-For` correctly. Exposed without such an edge, a client could spoof its address.
- **One test at a time,** with at most 10 proxy locations per test. Checks run one after another, and each request may take up to the 8-second timeout, so a test against slow locations takes a while.
- **Not a browser.** Checks send `HEAD` (or one small `GET`), execute no JavaScript and download nothing, and only ports 80 and 443 are allowed. A "Reachable 200" means the server answered, not that the page rendered correctly.
- **Proxy hop in the timings.** Every proxied timing includes the hop from the GeoCheck server to the proxy, so the numbers are useful for comparing locations, not as absolute visitor latency.
- **Datacenter proxies are often blocked** by bot protection. GeoCheck labels this clearly but cannot show what real visitors in that country see.
- **SOCKS5** is implemented and unit-tested, but Webshare imports are recorded as HTTP, and SOCKS5 has not been tested against a live provider.
- **No offline mode.** Every response is sent with `Cache-Control: no-store`.
- **Admin sign-in uses HTTP Basic,** so there is no sign-out button or session expiry beyond the browser's own handling.
- **First-run seed.** On first start, `app/storage.py` adds `https://example.com/` to the admin site list as a sample. Change or remove it for your own deployment.

---

<p align="center">
  Designed and built by <a href="https://github.com/Gazzy-Software-Labs"><strong>Gazzy Software Labs</strong></a> · <a href="mailto:gazzylabs@gmail.com">gazzylabs@gmail.com</a><br>
  <sub><a href="../README.md">← All project showcases</a></sub>
</p>
