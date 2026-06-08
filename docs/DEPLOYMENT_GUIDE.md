# Deployment Guide — Coolify + Payload CMS + Hetzner

> How to deploy a PL Agent Payload project to production.
> This is a framework-level guide. Project-specific details (domains, IPs, env var values) belong in the project's `docs/internal/` folder, not here.

---

## Core Principle

Deployment is a planned milestone, not a reactive scramble. Plan the full path — server, database, DNS, SSL, email, analytics, monitoring — before the first deploy attempt. Every reactive fix during replay.jp's deployment introduced a new issue.

---

## Architecture Overview

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────────┐
│  Cloudflare  │────▶│   Coolify     │────▶│  Next.js + Payload  │
│  CDN + DNS   │     │  (Traefik)   │     │  (Docker container) │
│  + SSL edge  │     │  + SSL origin│     │                     │
└─────────────┘     └──────┬───────┘     └─────────────────────┘
                           │
                    ┌──────┴───────┐
                    │  Postgres    │
                    │  (Docker)    │
                    └──────────────┘
```

**Two-app architecture:**
- **Production app** — manual deploy, real domain, production database
- **Staging app** — auto-deploy on push to main, staging domain, staging database
- Both run on the same Hetzner server via Coolify
- Each has its own Postgres database (separate Coolify resources)

---

## Server Selection

**Recommended:** Hetzner Cloud, Singapore region (for Japan-targeting sites), CPX32 or higher.

| Plan | RAM | Cost | Suitability |
|------|-----|------|-------------|
| CPX22 | 4GB | ~$18/mo | Single app only. OOM risk with staging + production |
| CPX32 | 8GB | ~$38/mo | Production + staging + Postgres comfortably |
| CPX42 | 16GB | ~$66/mo | Multiple production sites |

**Hard rule:** 4GB is not enough for two Next.js apps + Postgres + Coolify. Start with 8GB minimum.

---

## Pre-Deployment Checklist

Before the first deploy attempt, verify ALL of these in the codebase:

### 1. Postgres from day one
- Project uses `@payloadcms/db-postgres` adapter
- `push: true` only in dev (`push: process.env.NODE_ENV !== 'production'`)
- All `@payloadcms/*` packages on the same version
- SQLite adapter is not present

### 2. No build-time database access
- All `generateStaticParams()` return `[]` (empty arrays)
- No Payload queries execute during `next build`
- Routes that need ISR use `revalidate` + empty `generateStaticParams`, not build-time queries

### 3. Health check endpoint exists
- `/api/healthz` route returns `200 OK` with a simple JSON response
- Must NOT depend on Payload initialization or database connection
- Must NOT require authentication

**Why `/api/healthz`:** Previous attempts with `/api/users/me` and `/admin` failed because they depend on database and auth. The healthcheck must be independent of the application stack.

### 4. Migrations run before app startup
```json
{
  "migrate": "cross-env NODE_OPTIONS=--no-deprecation payload migrate",
  "start": "pnpm migrate && cross-env NODE_OPTIONS=--no-deprecation next start"
}
```
The `start` script runs migrations first, then starts Next.js. Coolify calls this automatically. Match the package-manager prefix in the `start` script to the project's chosen package manager (`pnpm migrate` shown here; use `npm run migrate` for an npm project).

### 5. GCS import map generated
If using `@payloadcms/storage-gcs`:
- Run `payload generate:importmap` locally and commit the output
- Without this, the admin UI is blank (components not found)
- Re-run after adding any new Payload plugin

### 6. Environment variables documented
Create `.env.example` listing every required env var with comments. Never commit actual values.

---

## Coolify Setup

### Creating the Postgres Resource

In Coolify dashboard:
1. **Resources** → **New** → **PostgreSQL**
2. Name it descriptively (e.g., `project-production-db`)
3. Note the internal hostname Coolify assigns — use this in `DATABASE_URI`
4. Create a separate Postgres resource for staging

**Connection string format:**
```
postgres://USER:PASSWORD@INTERNAL_HOSTNAME:5432/DB_NAME
```

**Rules:**
- No special characters in the password — letters and numbers only
- One database per environment (staging, production)
- One Postgres resource per environment is cleanest
- Use Coolify's internal hostname, not `localhost`

### Creating the Application

1. **Resources** → **New** → **Application** → **Private Repository (with GitHub App)**
2. Select your repo and branch (`main`)
3. Configure:

| Setting | Value |
|---------|-------|
| Build Pack | Nixpacks (auto-detected) |
| Port | 3000 |
| Install Command | (leave blank — auto-detected) |
| Build Command | (leave blank — Nixpacks auto-detects from your lockfile, e.g. `pnpm build` or `npm run build`) |
| Start Command | (leave blank — uses `package.json` start script) |
| Static Site | unchecked |

### Health Check Configuration

| Setting | Value |
|---------|-------|
| Type | HTTP |
| Method | GET |
| Scheme | http |
| Host | localhost |
| Path | `/api/healthz` |
| Return Code | 200 |
| Interval | 5 seconds |
| Timeout | 5 seconds |
| Retries | 10 |
| Start Period | 300 seconds |

**Start Period of 300 seconds** is important — the first build takes time. Without adequate start period, Coolify kills the container before migrations finish.

### Domain Configuration

Add the production domain with `https://` prefix. Coolify + Traefik auto-provisions SSL via Let's Encrypt.

For production, configure:
- `https://yourdomain.com`
- `https://www.yourdomain.com` (if needed)
- Direction: Allow www and non-www (handle redirect in Cloudflare, not Coolify)

### Auto Deploy Setting

| Environment | Auto Deploy |
|-------------|-------------|
| Staging | Enabled (deploys on every push to main) |
| Production | Disabled (manual deploy after staging verification) |

Production manual deploy workflow: push to main → staging auto-deploys → verify on staging → click Deploy in Coolify for production.

### Resource Limits

No CPU/memory limits needed for a single-project server. Coolify runs containers without limits by default. The container uses whatever the server has available.

---

## Environment Variables

### Required for Every Payload Project

| Variable | Build | Runtime | Notes |
|----------|-------|---------|-------|
| `DATABASE_URI` | | ✅ | Postgres connection string using Coolify internal hostname |
| `PAYLOAD_SECRET` | | ✅ | Random hex string. Different per environment. |
| `NEXT_PUBLIC_SERVER_URL` | ✅ | ✅ | Must be buildtime AND runtime. The public URL of the site. |

### Common Additional Variables

| Variable | Build | Runtime | Notes |
|----------|-------|---------|-------|
| `GCS_BUCKET` | | ✅ | Google Cloud Storage bucket name |
| `GCS_PROJECT_ID` | | ✅ | Google Cloud project ID |
| `GOOGLE_APPLICATION_CREDENTIALS` | | ✅ | Full service account JSON (enable multiline in Coolify) |
| `SMTP_USER` | | ✅ | Email SMTP username |
| `SMTP_PASSWORD` | | ✅ | Email SMTP password |
| `EMAIL_FROM_ADDRESS` | | ✅ | Sender email address |
| `EMAIL_FROM_NAME` | | ✅ | Sender display name |
| `INQUIRY_NOTIFY_EMAIL` | | ✅ | Where admin notifications go |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | ✅ | ✅ | Cloudflare Turnstile public key |
| `TURNSTILE_SECRET_KEY` | | ✅ | Cloudflare Turnstile secret |
| `INDEXNOW_KEY` | | ✅ | IndexNow API key for search engine notification |
| `STAGING_SEED_ALLOWED` | | ✅ | Set temporarily for initial seed, then remove. Runtime only — buildtime causes deployment failure. |

**Critical:**
- `NEXT_PUBLIC_SERVER_URL` MUST be set as buildtime. Without it, Next.js image remote patterns fail at build time.
- `STAGING_SEED_ALLOWED` must NOT be set as buildtime. It must be runtime only or deployment fails.
- `GOOGLE_APPLICATION_CREDENTIALS` — paste the full JSON content into the env var field and enable the multiline checkbox in Coolify.

---

## DNS and Cloudflare

### Cloudflare Setup (recommended)

1. Add your domain to Cloudflare (free plan)
2. Change nameservers at your domain registrar to Cloudflare's assigned nameservers
3. Wait for propagation (minutes to hours)

### DNS Records

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | @ (root) | Server IP | Proxied (orange) |
| CNAME | www | root domain | Proxied (orange) |
| CNAME | mail | root domain | DNS only (gray) |
| MX | @ | aspmx.l.google.com (priority 1) | DNS only |
| MX | @ | alt1.aspmx.l.google.com (priority 5) | DNS only |
| MX | @ | alt2.aspmx.l.google.com (priority 5) | DNS only |

**Critical:** `mail` subdomain must be DNS only (gray cloud). Proxying email records breaks mail delivery.

### SSL Configuration

- **SSL/TLS mode:** Full (strict) — because Coolify already has Let's Encrypt origin cert
- **Always Use HTTPS:** Enable
- **Minimum TLS Version:** 1.2

### Email Authentication

Add these TXT records in Cloudflare:

**SPF:**
```
Name: @
Value: v=spf1 include:_spf.google.com ~all
```

**DMARC:**
```
Name: _dmarc
Value: v=DMARC1; p=quarantine; rua=mailto:your-email@domain.com
```

**DKIM:**
- Generate in Google Workspace Admin → Apps → Gmail → Authenticate Email
- Add the TXT record Cloudflare with the selector Google provides (usually `google._domainkey`)
- Click "Start Authentication" in Google Workspace after adding the DNS record

### Cloudflare Cache Rules

Create cache rules for ISR routes and static assets:

**Rule 1: ISR HTML pages**
- Name: `ISR HTML — respect origin Cache-Control`
- Match: URI Path starts with each ISR-eligible route pattern (e.g., `/services/`, `/articles/`, `/portfolio/`)
- Cache eligibility: Eligible for cache
- Edge TTL: Use cache-control header if present, bypass cache if not

**Rule 2: Next.js optimized images**
- Name: `Cache Next.js Images`
- Match: URI Path starts with `/_next/image`
- Cache eligibility: Eligible for cache
- Edge TTL: 1 month

**Rule 3: Next.js static assets**
- Name: `Cache Next.js Static`
- Match: URI Path starts with `/_next/static`
- Cache eligibility: Eligible for cache
- Edge TTL: 1 month

### Cloudflare Redirect Rules

**www to non-www:**
- When: Hostname equals `www.yourdomain.com`
- Redirect to: `https://yourdomain.com`
- Preserve path and query string: Yes
- Status: 301

**Domain forwarding (for portfolio domains):**
- When: Hostname equals `forwarded-domain.com`
- Redirect to: `https://yourdomain.com/domains/forwarded-domain-slug?utm_source=forwarded-domain.com&utm_medium=redirect&utm_campaign=domain_portfolio`
- Status: 301

### Cloudflare Settings to Avoid

- **Do NOT enable Cloudflare Web Analytics / RUM** — it injects `beacon.min.js` which can cause CSP violations
- **Do NOT enable Cloudflare managed robots.txt** — manage robots.txt in your codebase
- **Cloudflare Insights beacon** — if Cloudflare injects it by default, add `https://static.cloudflareinsights.com` to your CSP `script-src` and `connect-src`

---

## Verification After Deploy

After first deploy, confirm these to ensure it's live:

```bash
# Verify Cloudflare is proxying
curl -sI https://yourdomain.com | grep -iE "server|cf-ray"
# Expected: server: cloudflare, cf-ray: {hash}

# Verify ISR cache working
curl -sI https://yourdomain.com/domains/any-slug | grep -iE "cf-cache-status|x-nextjs-cache"
# First request: cf-cache-status: MISS
# Second request: cf-cache-status: HIT

# Verify healthcheck
curl -s https://yourdomain.com/api/healthz
# Expected: 200 OK with JSON response

# Verify no Critical-CH redirect overhead
curl -sI https://yourdomain.com/about | grep -iE "accept-ch|critical-ch"
# Expected: empty (no Accept-CH on frontend routes)

# Verify email authentication
dig yourdomain.com TXT +short | grep spf
dig _dmarc.yourdomain.com TXT +short
dig google._domainkey.yourdomain.com TXT +short
```

---

## Analytics Setup

### Google Tag Manager + GA4

1. Create GA4 property at analytics.google.com
2. Create GTM container at tagmanager.google.com
3. In GTM: create GA4 Configuration tag with Measurement ID, trigger on All Pages
4. Set GTM Container ID in production admin Site Settings
5. Cookie consent banner appears automatically (GTM-gated by design)
6. Create conversion event tags in GTM for form submissions
7. Mark events as key events in GA4

### Internal Traffic Filtering

In GA4: Admin → Data Streams → Configure tag settings → Define internal traffic:
- Add your IPv4 and IPv6 addresses
- Admin → Data Settings → Data Filters → Activate the Internal Traffic filter

### Search Console

1. Add property at search.google.com/search-console
2. Verify via DNS TXT record in Cloudflare
3. Submit sitemap: `https://yourdomain.com/sitemap.xml`
4. Link to GA4: Admin → Product Links → Search Console Links

### Bing Webmaster Tools

1. Add site at bing.com/webmasters
2. Verify via DNS CNAME record in Cloudflare (set to DNS only / gray cloud)
3. Submit sitemap

### IndexNow

- Store key in `INDEXNOW_KEY` env var
- Key file served dynamically at `/{INDEXNOW_KEY}.txt`
- `afterChange` and `afterDelete` hooks on all public collections ping IndexNow automatically
- Verify submissions in Bing Webmaster Tools IndexNow report

---

## CSP Headers for Third-Party Services

When adding external services, update `script-src` and `connect-src` in `src/proxy.ts`:

| Service | script-src | connect-src | img-src |
|---------|-----------|-------------|---------|
| GTM | `https://www.googletagmanager.com` | `https://www.googletagmanager.com` | |
| GA4 | `https://www.google-analytics.com` | `https://analytics.google.com` `https://stats.g.doubleclick.net` `https://www.google.com` `https://www.google-analytics.com` | `https://www.google-analytics.com` `https://stats.g.doubleclick.net` |
| Turnstile | `https://challenges.cloudflare.com` | `https://challenges.cloudflare.com` | |
| CF Insights | `https://static.cloudflareinsights.com` | `https://static.cloudflareinsights.com` | |

---

## Post-Launch Workflow

### Code-only changes (no schema change)
Push → staging auto-deploys → verify → manual deploy production. No reseed needed.

### Schema changes
Update schema → generate migration → push → staging auto-deploys → verify content survives migration → manual deploy production. Migration runs automatically via the `start` script.

### Content changes
Edit in production admin. Production database is the source of truth after launch. Do not reseed production.

### Reproducing production bugs locally
Take a production DB backup → restore locally → reproduce → fix → test → deploy fix.

### Staging reset
Drop staging schema → deploy → create admin account → seed. Staging is disposable. Production is not.

---

## Server Maintenance

### Docker cleanup (manual)
```bash
docker image prune -af --filter "until=168h"
docker builder prune -af --filter "until=168h"
```

### Automated weekly cleanup (recommended)
```bash
crontab -e
# Add this line:
0 4 * * 0 docker image prune -af --filter "until=168h" && docker builder prune -af --filter "until=168h" >> /var/log/docker-prune.log 2>&1
```

### Checking container health
```bash
docker ps --format "{{.Names}} {{.Status}}"
docker stats --no-stream
```

### OOM Prevention
- Monitor with `docker stats --no-stream` — check memory usage
- Stop staging when not actively testing to free memory
- If OOM occurs: power cycle server from Hetzner dashboard → containers auto-restart
- Consider upgrading server tier if OOM recurs

---

## Lessons Learned (from replay.jp)

These are real failures that cost hours to debug. The rules above prevent all of them.

1. **SQLite worked locally, failed in Docker.** SQLite `push:true` is dev-only. Migrations are not portable between SQLite and Postgres adapters. Start with Postgres.

2. **`generateStaticParams` queried the database at build time.** Docker builds have no database. Return empty arrays.

3. **Wrong healthcheck path caused restart loops.** `/api/users/me` and `/admin` both depend on database and auth. Use `/api/healthz` — a standalone endpoint.

4. **Admin login redirect loop on HTTP.** Payload cookies need HTTPS. Never debug auth on HTTP or non-canonical hosts. Use real HTTPS domains from the start.

5. **4GB RAM OOM killed both apps.** Running staging + production + Postgres on 4GB is too tight. Use 8GB minimum.

6. **`STAGING_SEED_ALLOWED` as buildtime broke deployment.** Some env vars must be runtime-only. Next.js inlines `process.env` reads at build time.

7. **Old SQLite migrations carried into Postgres.** Delete all SQLite migrations and regenerate fresh for Postgres. Never mix adapter migrations.

8. **GCS admin UI blank after deploy.** `payload generate:importmap` must be run and committed. Without it, admin components are not found.

9. **Critical-CH header caused 900ms redirect on every page.** Payload's `@payloadcms/next/withPayload` injects `Accept-CH: Sec-CH-Prefers-Color-Scheme` globally for admin dark mode. Scope it to `/admin` only via `next.config.js` headers.

10. **Cloudflare TTFB regression after DNS migration.** Cloudflare returns `cf-cache-status: DYNAMIC` for HTML by default. Create explicit cache rules for ISR routes to get edge caching.

11. **Docker build cache filled the disk to 75%.** 66 deployments accumulated 27GB of build cache. Set up weekly automated pruning.

---

## What NOT to Do

1. **Do NOT reseed production** after initial launch. Production DB is the source of truth.
2. **Do NOT use `push:true` in production.** Use migrations.
3. **Do NOT mix SQLite and Postgres migrations** in the same project.
4. **Do NOT debug auth on HTTP** or non-canonical hosts.
5. **Do NOT use special characters in Postgres passwords** on Coolify.
6. **Do NOT set `STAGING_SEED_ALLOWED` as buildtime** in Coolify.
7. **Do NOT skip the health check endpoint.** Build `/api/healthz` before deploying.
8. **Do NOT deploy without a tested migration path.** Test migrations on staging first.
9. **Do NOT proxy email DNS records** through Cloudflare. Mail records must be DNS only (gray cloud).
10. **Do NOT rely on Cloudflare to cache HTML automatically.** Create explicit cache rules for ISR routes.
