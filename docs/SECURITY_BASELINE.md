# Security Baseline

> Minimum security checklist for every PL Agent project before production.
> Based on lessons from the rePlay Domains M23 security audit.

---

## Pre-Production Security Audit

Run this audit as a dedicated milestone before any site goes live.

### 1. Secrets in Git History (HIGHEST PRIORITY)

Scan the full git history for accidentally committed credentials:
```bash
git log --all -p | grep -iE "password|secret|api_key|token|database_url|mongodb|postgres|jwt_secret|private_key"
```

**If anything is found: STOP immediately.** Rotate the credential before continuing. Even deleted files persist in git history.

**Standing rule:** Never record raw secret values in audit reports, STOP outputs, or any committed file. Log only: secret type, file/commit location, and a redacted fingerprint.

### 2. Client Bundle Exposure

Next.js leaks server-side env variables if `NEXT_PUBLIC_` prefix is misused:
```bash
pnpm build   # or: npm run build
grep -r "DATABASE\|SECRET\|API_KEY\|PASSWORD\|TOKEN" .next/static/ .next/server/
```

Only `NEXT_PUBLIC_` variables should appear in client bundles.

### 3. Admin Access Hardening

Payload CMS admin at `/admin` is publicly accessible by default:

- [ ] `maxLoginAttempts` set (recommended: 5)
- [ ] `lockTime` set (recommended: 600000 — 10 minutes)
- [ ] `tokenExpiration` set (recommended: 7200 — 2 hours)
- [ ] Cookie flags: `sameSite: 'Lax'`, `secure: true` in production
- [ ] No default/weak credentials

### 4. API Endpoint Audit

Payload creates REST endpoints automatically:

- [ ] Map every `/api/*` endpoint
- [ ] Verify public vs authenticated access on each
- [ ] Check `/api/users` doesn't expose user data publicly
- [ ] Verify form submission endpoints validate input
- [ ] Check all collection access control configs

### 5. Input Sanitization

- [ ] No `dangerouslySetInnerHTML` with unsanitized user input
- [ ] Form inputs validated (email format, length limits)
- [ ] Search queries sanitized
- [ ] Rich text output sanitized
- [ ] Honeypot fields working on public forms

### 6. Security Headers

Add via Next.js middleware (typically `src/middleware.ts` or `src/proxy.ts` depending on your project's middleware setup):

- [ ] Content-Security-Policy (separate policies for frontend and admin)
- [ ] X-Frame-Options: DENY
- [ ] X-Content-Type-Options: nosniff
- [ ] Strict-Transport-Security (production only)
- [ ] Referrer-Policy: strict-origin-when-cross-origin
- [ ] Permissions-Policy

**Verify on multiple routes:** `/`, `/admin`, and at least one `/api/*` route.

### 7. CSRF Protection

- [ ] CSRF config in `payload.config.ts`
- [ ] `csrf: [getServerSideURL()].filter(Boolean)`

### 8. GraphQL

- [ ] Disable if unused: `graphQL: { disable: true }`

### 9. Dependency Audit

```bash
pnpm audit   # or: npm audit
```

- [ ] Document all vulnerabilities with severity
- [ ] Fix what's directly patchable
- [ ] Document transitive vulnerabilities in KNOWN_ISSUES

### 10. Claude Code Environment

- [ ] `permissions.deny` covers: `~/.ssh/*`, `~/.aws/*`, `~/.config/gh/*`, `~/.netrc`
- [ ] No sensitive paths in `permissions.allow`
- [ ] MCP configs don't expose credentials or sensitive directories

---

## GitHub Hardening

### Free for all repos:
- [ ] Branch protection on main (require PR, prevent force push)
- [ ] Dependency graph enabled
- [ ] Dependabot alerts enabled
- [ ] Dependabot security updates enabled
- [ ] Actions default token permissions set to read-only
- [ ] 2FA enabled on account
- [ ] Review repo access — no unexpected collaborators or deploy keys
- [ ] Review authorized OAuth apps

### When repo goes public:
- [ ] CodeQL code scanning enabled
- [ ] Secret scanning + push protection enabled
- [ ] SECURITY.md with disclosure policy
- [ ] Private vulnerability reporting enabled

---

## Standing Rules

- `/security-review` is a Developer-run slash command, not EngAI
- Never commit secrets, even temporarily
- `unsafe-inline` in CSP is acceptable for GTM — document as known limitation, plan nonce-based CSP as future improvement
- When removing files from git tracking (`git rm --cached`), warn Developer that files will be deleted from disk on next branch merge

---

## Post-Audit

- Security audit report saved to `docs/plans/audits/[milestone]-security-audit/`
- GitHub hardening actions documented for Developer manual execution
- All findings with severity ratings in the audit report
- Transitive dependency vulnerabilities documented in KNOWN_ISSUES.md
