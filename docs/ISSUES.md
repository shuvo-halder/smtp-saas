# Open Issues Register

> **This is a mirror of the GitHub issue tracker, kept in-repo so that AI agents and
> contributors can see outstanding work without network access.**
>
> - **Source of truth:** <https://github.com/shuvo-halder/smtp-saas/issues>
> - **Audit date:** 2026-12-14
> - **Audited commit:** `9444c71` (`main`)
> - **Scope:** full repository - Laravel API, Next.js frontend, Postfix/Dovecot/nginx/roundcube configs, scripts, docs.
>
> When an issue is closed on GitHub, mark it `CLOSED` here in the same change set.
> Do not open a second tracker.

---

## 1. Severity Legend

| Severity | Meaning |
|---|---|
| **Critical** | Data loss, auth bypass, or total outage. Fix before any deploy. |
| **High** | Blocks a core user flow, or a realistic abuse vector. |
| **Medium** | Wrong behaviour on realistic configurations, or operational blind spot. |
| **Low** | Maintainability, documentation, developer experience. |

---

## 2. Summary

| ID | GitHub | Severity | Area | Title | Status |
|---|---|---|---|---|---|
| ISSUE-01 | [#1](https://github.com/shuvo-halder/smtp-saas/issues/1) | High | Auth / Frontend | Email verification link returns 404 | `OPEN` |
| ISSUE-02 | [#2](https://github.com/shuvo-halder/smtp-saas/issues/2) | High | Auth / Frontend | Password reset link returns 404 | `OPEN` |
| ISSUE-03 | [#3](https://github.com/shuvo-halder/smtp-saas/issues/3) | High | Security | Auth endpoints have no rate limiting | `OPEN` |
| ISSUE-04 | [#4](https://github.com/shuvo-halder/smtp-saas/issues/4) | High | Security / Mail | Dovecot/Postfix auth ignore `users.status` and `plan_expires_at` | `OPEN` |
| ISSUE-05 | [#5](https://github.com/shuvo-halder/smtp-saas/issues/5) | Medium-High | Infrastructure | Mail map config drift between `postfix-config/` and `server-configs/` | `OPEN` |
| ISSUE-06 | [#6](https://github.com/shuvo-halder/smtp-saas/issues/6) | High | Security | `DatabaseSeeder` creates a default admin with a known password | `OPEN` |
| ISSUE-07 | [#7](https://github.com/shuvo-halder/smtp-saas/issues/7) | Low | Maintenance | Add a root `.gitignore` | `OPEN` |
| ISSUE-08 | [#8](https://github.com/shuvo-halder/smtp-saas/issues/8) | Medium | Bug / DNS | Hardcoded `mail.mailsaas.com` fallback leaks into DNS and SMTP output | `OPEN` |
| ISSUE-09 | [#9](https://github.com/shuvo-halder/smtp-saas/issues/9) | Medium | Tech debt / Frontend | Two parallel tenant UIs: `(dashboard)` and `(tenant)/[subdomain]` | `OPEN` |
| ISSUE-10 | [#10](https://github.com/shuvo-halder/smtp-saas/issues/10) | Low | Documentation | Docs drift: backups described as unimplemented | `OPEN` |
| ISSUE-11 | [#11](https://github.com/shuvo-halder/smtp-saas/issues/11) | Medium | Operations | No PITR and offsite replication is optional | `OPEN` |
| ISSUE-12 | [#12](https://github.com/shuvo-halder/smtp-saas/issues/12) | Medium | Ops / Security | Policy daemon fails open with no alerting or supervision | `OPEN` |
| ISSUE-13 | [#13](https://github.com/shuvo-halder/smtp-saas/issues/13) | Medium | CI | No CI pipeline for 612 backend tests or the frontend build | `OPEN` |
| ISSUE-14 | [#14](https://github.com/shuvo-halder/smtp-saas/issues/14) | Medium | Bug / Frontend | Edge middleware hardcodes reserved subdomains, breaks on multi-label TLDs | `OPEN` |

**Totals:** 14 open - 5 High (all security-related), 1 Medium-High, 6 Medium, 2 Low.

### Suggested fix order

1. **ISSUE-01 + ISSUE-02 + ISSUE-03** - one PR: the auth surface is currently
   unusable (409/404) and unthrottled. Fixing the two pages and the limiters together
   gives a complete, testable registration/login/reset flow.
2. **ISSUE-04** - suspension must actually stop mail.
3. **ISSUE-06** - remove the public default admin credential.
4. **ISSUE-05** - make "delete mailbox/domain" truthful for the MTA.
5. Remaining bug/ops items in any order.

---

## 3. Issue Details

### ISSUE-01 - Email verification link returns 404

- **GitHub:** [#1](https://github.com/shuvo-halder/smtp-saas/issues/1)
- **Severity:** High
- **Labels:** `bug`, `security`
- **Affected:** `laravel-panel/app/Http/Controllers/Api/AuthController.php`, `frontend/src/app/(auth)/`

**Problem**
The backend builds a verification URL pointing at the frontend, but no matching
Next.js route exists, so every link lands on a 404.

**Evidence**
- `AuthController.php:57` and `:184` build
  `{frontend_url}/verify-email?id=...&hash=...&expires=...&signature=...`.
- Backend endpoint exists: `POST /api/auth/verify-email` (`routes/api.php:23`).
- `frontend/src/app/(auth)/` contains only `login`, `register`, `forgot-password`.

**Impact**
Registration cannot be completed through the UI. The Step 47 HMAC/expiry
hardening is never exercised by real users.

**Proposed fix**
Add `frontend/src/app/(auth)/verify-email/page.tsx`; forward the query
parameters to `/api/auth/verify-email`; render success / expired / invalid
states; redirect to `/login`. Move all copy to `frontend/messages/en.json`.

**Acceptance criteria**
- [ ] Link opens a page instead of 404.
- [ ] Valid token verifies and shows success.
- [ ] Expired or tampered token shows an error with no state mutation.
- [ ] Re-clicking an already-verified link shows success (idempotent).

---

### ISSUE-02 - Password reset link returns 404

- **GitHub:** [#2](https://github.com/shuvo-halder/smtp-saas/issues/2)
- **Severity:** High
- **Labels:** `bug`, `security`
- **Affected:** `laravel-panel/app/Http/Controllers/Api/PasswordResetController.php`, `frontend/src/app/(auth)/`

**Problem**
`PasswordResetController` builds a reset URL to `/reset-password`, but the
frontend never implemented that page.

**Evidence**
- `PasswordResetController.php:40` builds
  `{frontend_url}/reset-password?token=...&email=...`.
- Backend endpoint exists: `POST /api/auth/reset-password` (`routes/api.php:26`).
- Frontend has `(auth)/forgot-password` only.

**Impact**
Users can request a reset but can never complete it, leaving them locked out.

**Proposed fix**
Add `frontend/src/app/(auth)/reset-password/page.tsx`; prefill the email from
the query string; collect password + confirmation; POST to
`/api/auth/reset-password`; handle invalid/expired token and weak password;
redirect to `/login` on success.

**Acceptance criteria**
- [ ] Reset link opens a working form.
- [ ] Successful reset invalidates the token and allows login with the new password.
- [ ] Expired/invalid token shows a clear error.

---

### ISSUE-03 - Auth endpoints have no rate limiting

- **GitHub:** [#3](https://github.com/shuvo-halder/smtp-saas/issues/3)
- **Severity:** High
- **Labels:** `security`, `bug`
- **Affected:** `laravel-panel/routes/api.php`, `laravel-panel/app/Providers/`, `laravel-panel/bootstrap/app.php`

**Problem**
`/api/auth/login`, `/api/auth/register` and `/api/auth/forgot-password` have no
throttle middleware anywhere in the stack.

**Evidence**
- `routes/api.php:21,22,25,26` - no `throttle:*` on auth routes.
- No `RateLimiter::for(...)` definitions in `app/Providers` or `bootstrap/app.php`.
- Only DNS routes are throttled: `routes/api.php:81-83`.
- Nginx `login_limit` (`nginx-config/emailsaas.conf`) covers only the panel/webmail
  vhosts, not direct API access.

**Impact**
Unlimited password guessing, account/email enumeration, registration spam, and
transactional-mail abuse.

**Proposed fix**
Define named limiters: `login` (5/min per email+IP, 20/min per IP), `register`
(3/min per IP), `password-reset` (3/min per email+IP). Apply to the auth routes,
return `429` with `Retry-After`, and log throttled attempts through
`SecurityAuditLogger`.

**Acceptance criteria**
- [ ] 6th login attempt inside a minute returns 429.
- [ ] Feature tests cover each limiter.
- [ ] Legitimate retry succeeds after the window.

---

### ISSUE-04 - Dovecot/Postfix auth ignore `users.status` and `plan_expires_at`

- **GitHub:** [#4](https://github.com/shuvo-halder/smtp-saas/issues/4)
- **Severity:** High
- **Labels:** `security`, `bug`
- **Affected:** `dovecot-config/dovecot-sql.conf.ext`, `postfix-config/mysql-virtual-sender-login-maps.cf`, `server-configs/mysql-virtual-sender-login-maps.cf`

**Problem**
Mail authentication checks the mailbox and the parent domain, but never the
owning tenant's status or subscription. The API enforces this with
`EnsureActiveSubscription`; the mail stack does not.

**Evidence**
- `dovecot-sql.conf.ext:13-17` and `:20-28` filter on `mailboxes.is_active = 1`
  and `domains.status = 'active'` only.
- `postfix-config/mysql-virtual-sender-login-maps.cf:5` - same filters, no `users` join.
- `app/Http/Middleware/EnsureActiveSubscription.php` gates the API only.

**Impact**
Suspended or expired tenants keep SMTP/IMAP access until
`tenant:suspend-expired` flips **every** domain row. If the scheduler fails,
mail keeps flowing indefinitely.

**Proposed fix**
Join `users` in the Dovecot/Postfix queries and require `users.status = 'active'`
plus a valid `plan_expires_at` (with an explicit admin-exempt condition), or add
a denormalized `is_deliverable` / `is_servable` flag maintained transactionally
by the application.

**Acceptance criteria**
- [ ] Suspended tenant cannot AUTH via SMTP or IMAP.
- [ ] Expired subscription blocks AUTH within one scheduler tick.
- [ ] Admin-exempt tenants still authenticate.
- [ ] Regression test covers both paths.

---

### ISSUE-05 - Mail map config drift

- **GitHub:** [#5](https://github.com/shuvo-halder/smtp-saas/issues/5)
- **Severity:** Medium-High
- **Labels:** `bug`, `security`
- **Affected:** `postfix-config/mysql-virtual-*.cf`, `server-configs/mysql-virtual-*.cf`, `dovecot-config/dovecot-sql.conf.ext`

**Problem**
Three variants of the same lookups exist and disagree on soft-delete filtering
and credential placeholders.

**Evidence**
- 3 `deleted_at` occurrences across `server-configs/mysql-virtual-*.cf` versus 6
  in `postfix-config/mysql-virtual-*.cf`.
- `server-configs/mysql-virtual-mailbox-maps.cf:8` and
  `server-configs/mysql-virtual-sender-login-maps.cf:5` omit
  `domains.deleted_at IS NULL` / `mailboxes.deleted_at IS NULL`.
- `postfix-config/*.cf` hardcode `laravel_db_user` / `laravel_db_password` /
  `email_saas_db`; `server-configs/*.cf` use `__DB_USER__` / `__DB_PASS__` /
  `__DB_NAME__` substituted by `scripts/install.sh`.

**Impact**
Depending on which directory is deployed, a soft-deleted mailbox or domain still
receives and authenticates mail, or literal placeholder credentials ship.

**Proposed fix**
Pick one canonical placeholder-based source, regenerate or delete the other, add
`deleted_at IS NULL` to every query, and add a CI check that the copies stay
identical if both are kept.

**Acceptance criteria**
- [ ] Soft-deleting a mailbox or domain stops SMTP/IMAP routing.
- [ ] No hardcoded DB credentials remain in tracked config.
- [ ] Deployment docs point to a single map directory.

---

### ISSUE-06 - `DatabaseSeeder` creates a default admin with a known password

- **GitHub:** [#6](https://github.com/shuvo-halder/smtp-saas/issues/6)
- **Severity:** High (if ever run against production)
- **Labels:** `security`, `bug`
- **Affected:** `laravel-panel/database/migrations/DatabaseSeeder.php`

**Problem**
The seeder hardcodes an admin account and prints its password.

**Evidence**
- `DatabaseSeeder.php:73` - `['email' => 'admin@yourdomain.com']`.
- `:82` prints `password: ChangeMe@1234!`.
- The literal is visible in a public repository.

**Impact**
Running `php artisan db:seed` in production yields a fully privileged admin with
a publicly known password. No forced rotation exists.

**Proposed fix**
Read `ADMIN_EMAIL` / `ADMIN_PASSWORD` from the environment; abort when
`APP_ENV=production` and either is unset; force rotation on first login; stop
echoing the password.

**Acceptance criteria**
- [ ] Seeder refuses to create an admin in production without env credentials.
- [ ] No password literal in tracked code.
- [ ] Seeded admin is forced to rotate the password on first login.

---

### ISSUE-07 - Add a root `.gitignore`

- **GitHub:** [#7](https://github.com/shuvo-halder/smtp-saas/issues/7)
- **Severity:** Low
- **Labels:** `good first issue`, `enhancement`
- **Affected:** repository root

**Problem**
Only `laravel-panel/.gitignore` and `frontend/.gitignore` exist; the root has none.

**Impact**
Root-level `.env`, `node_modules/`, `.next/`, `*.log`, OS/editor files can be
committed accidentally.

**Proposed fix**
Add a root `.gitignore` covering `.env*` (keep `!.env.example`), `node_modules/`,
`.next/`, `out/`, `vendor/`, `*.log`, `.DS_Store`, `Thumbs.db`, `.idea/`,
`.vscode/`.

**Acceptance criteria**
- [ ] Root `.gitignore` exists.
- [ ] `.env.example` files remain tracked.
- [ ] `git status` stays clean after installing dependencies at the root.

---

### ISSUE-08 - Hardcoded `mail.mailsaas.com` fallback

- **GitHub:** [#8](https://github.com/shuvo-halder/smtp-saas/issues/8)
- **Severity:** Medium
- **Labels:** `bug`
- **Affected:** `laravel-panel/app/Services/DnsVerificationService.php`, `laravel-panel/app/Services/TenantSmtpService.php`

**Problem**
When `MAIL_SERVER_HOST` is unset, services silently fall back to
`mail.mailsaas.com`, so other deployments publish wrong DNS records and SMTP
settings.

**Evidence**
- `DnsVerificationService.php:41` - `?: 'mail.mailsaas.com'`.
- `TenantSmtpService.php:34` - same fallback.
- `TenantSmtpService.php:58` - sample falls back to `user@yourdomain.com`.

**Impact**
The DNS wizard tells customers to point MX/SPF at the wrong host; correct
domains look broken in deliverability checks.

**Proposed fix**
Make `MAIL_SERVER_HOST` required, remove the `?:` fallbacks, surface a
configuration error in the wizard when unset, and replace the sample email.

**Acceptance criteria**
- [ ] No `mail.mailsaas.com` literal in `app/`.
- [ ] Unset host produces an explicit setup error, not a wrong record.
- [ ] Tests assert the configured host is used.

---

### ISSUE-09 - Two parallel tenant UIs

- **GitHub:** [#9](https://github.com/shuvo-halder/smtp-saas/issues/9)
- **Severity:** Medium
- **Labels:** `enhancement`, `help wanted`
- **Affected:** `frontend/src/app/(dashboard)/`, `frontend/src/app/(tenant)/[subdomain]/`, `frontend/src/middleware.ts`

**Problem**
Two tenant route trees implement the same screens and are wired to different
entry points.

**Evidence**
- `(dashboard)/` - dashboard, domains, mailboxes, aliases, smtp, billing,
  notifications, settings.
- `(tenant)/[subdomain]/` - dashboard, domains, mailboxes, billing, success, fail.
- `middleware.ts:27` rewrites subdomain traffic into the second tree.
- `app/page.tsx:15` redirects authenticated users to `/dashboard`.

**Impact**
Fixes land in one tree and miss the other; two data-fetching patterns drift;
extra bundle weight.

**Proposed fix**
Choose the canonical tree (currently `(dashboard)`), redirect or delete the
other, and update the middleware to rewrite into canonical paths.

**Acceptance criteria**
- [ ] One tenant UI implementation remains.
- [ ] Subdomain access and root access render the same pages.
- [ ] No orphaned components left behind.

---

### ISSUE-10 - Documentation drift around backups

- **GitHub:** [#10](https://github.com/shuvo-halder/smtp-saas/issues/10)
- **Severity:** Low
- **Labels:** `documentation`
- **Affected:** `docs/AI-HANDOFF.md`, `docs/IMPLEMENTATION.md`, `docs/IMPLEMENTATION-STATUS.md`, `README.md`

**Problem**
Two documents claim backup/DR is unimplemented while the code and
`IMPLEMENTATION-STATUS.md` show it is implemented.

**Evidence**
- `docs/AI-HANDOFF.md` and `docs/IMPLEMENTATION.md` carry stale "not implemented" notes.
- `app/Services/Backup/*` implements AES-256-GCM, manifests, GFS retention,
  verification, and optional offsite sync.
- `README.md`, `postfix-config/main.cf`, `nginx-config/emailsaas.conf`,
  `scripts/install.sh`, `roundcube-config/config.inc.php` still use
  `yourdomain.com` placeholders with no single replacement list.

**Impact**
Contributors and AI agents are told the wrong state and may rebuild existing
features; operators miss required substitutions.

**Proposed fix**
Reconcile the docs with `IMPLEMENTATION-STATUS.md`, add a "last verified"
marker per section, and add `docs/DEPLOYMENT-PLACEHOLDERS.md` listing every
placeholder and its environment variable.

**Acceptance criteria**
- [ ] No document claims backups are unimplemented.
- [ ] A single placeholder reference exists and is linked from the README.
- [ ] Docs state which document is authoritative for status.

---

### ISSUE-11 - No PITR, offsite replication optional

- **GitHub:** [#11](https://github.com/shuvo-halder/smtp-saas/issues/11)
- **Severity:** Medium
- **Labels:** `enhancement`, `help wanted`
- **Affected:** `app/Services/Backup/`, `frontend/src/types/index.ts`, `routes/console.php`

**Problem**
Nightly full backups exist, but the recovery point objective is up to 24 hours
and offsite replication can be disabled.

**Evidence**
- `frontend/src/types/index.ts:795` - `pitr: 'NOT IMPLEMENTED'`.
- `BackupHealthPosture.offsite.enabled` is configurable (`:782-788`).
- `backup:run --verify` runs daily at 02:00 only.

**Impact**
Up to 24 hours of tenant/billing data can be lost; host destruction with offsite
disabled is total loss.

**Proposed fix**
Enable MariaDB binary logging and document a PITR runbook; make offsite
mandatory in production; alert when the last offsite copy exceeds the RPO.

**Acceptance criteria**
- [ ] PITR runbook exists and has been rehearsed.
- [ ] Production backup fails loudly without offsite.
- [ ] Health page reports offsite staleness.

---

### ISSUE-12 - Policy daemon fails open without alerting

- **GitHub:** [#12](https://github.com/shuvo-halder/smtp-saas/issues/12)
- **Severity:** Medium
- **Labels:** `enhancement`, `security`
- **Affected:** `app/Services/OutboundQuotaService.php`, `app/Services/Policy/PolicyDecisionService.php`, `app/Console/Commands/PolicyDaemonCommand.php`

**Problem**
Outbound quota enforcement is fail-open by design, but there is no alert or
health signal when the policy path is degraded, and the daemon is a single
foreground process.

**Evidence**
- `OutboundQuotaService` returns `DUNNO` on Redis failure.
- Quota and abuse checks share the same Redis instance.
- `PolicyDaemonCommand` listens on `127.0.0.1:10031` in one process.
- `server-configs/mailsaas-policy.conf` exists but no restart/alert policy is documented.

**Impact**
A Redis outage or daemon crash silently disables quotas and abuse detection.

**Proposed fix**
Emit a critical log and notification for infrastructure-triggered `DUNNO`; add a
`policy_daemon` component to `SystemHealthService` that probes the socket;
supervise with systemd `Restart=always`; document the blast radius and kill switch.

**Acceptance criteria**
- [ ] Health page shows DEGRADED when Redis or the daemon is down.
- [ ] An alert fires within one scheduler interval.
- [ ] systemd unit restarts the daemon automatically.

---

### ISSUE-13 - No CI pipeline

- **GitHub:** [#13](https://github.com/shuvo-halder/smtp-saas/issues/13)
- **Severity:** Medium
- **Labels:** `enhancement`, `help wanted`
- **Affected:** repository root (`.github/workflows/`)

**Problem**
No `.github/workflows` exists, so nothing runs on push or pull request.

**Evidence**
- No `.github/` directory.
- 612 test methods under `laravel-panel/tests`.
- `php` is not installed on the local Windows dev machine; the docs route
  developers through WSL2, so local verification is inconsistent.

**Impact**
Regressions in tenancy isolation, quotas, billing IPN, or RBAC can merge unnoticed.

**Proposed fix**
Add `backend.yml` (PHP 8.2/8.3 matrix, MariaDB + Redis services, `php artisan test`)
and `frontend.yml` (`npm ci`, `npm run lint`, `npm run build`); cache dependencies;
require both checks on `main`.

**Acceptance criteria**
- [ ] Both workflows run on push and pull request.
- [ ] A failing test blocks merge.
- [ ] Frontend build must succeed with no type errors.

---

### ISSUE-14 - Edge middleware hardcodes reserved subdomains

- **GitHub:** [#14](https://github.com/shuvo-halder/smtp-saas/issues/14)
- **Severity:** Medium
- **Labels:** `bug`
- **Affected:** `frontend/src/middleware.ts`

**Problem**
Subdomain detection is a string heuristic with hardcoded values. It ignores the
`BASE_DOMAIN` setting documented in the README and mishandles hosts such as
`tenant.example.co.uk`.

**Evidence**
- `middleware.ts:11` - `reservedSubdomains = ['www', 'panel', 'api']`.
- `:21` - `hostParts.length > 2 || (hostname.includes('localhost') && hostParts.length > 1)`.
- `README.md:144` documents `BASE_DOMAIN=mailsaas.com`, never read by the middleware.
- `hostname` includes the port, so `tenant.localhost:3000` splits incorrectly.

**Impact**
Custom tenant domains and multi-label TLDs rewrite to the wrong path; new
reserved names require a code change and redeploy.

**Proposed fix**
Read `NEXT_PUBLIC_BASE_DOMAIN`/`BASE_DOMAIN` at build time, strip the port, only
treat a host as a tenant when it ends with `.<baseDomain>`, make reserved names
configurable, and handle apex/`www` explicitly.

**Acceptance criteria**
- [ ] `tenant.example.co.uk` resolves correctly.
- [ ] `mail.example.com` is not treated as a tenant when the base domain differs.
- [ ] Unit tests cover localhost, apex, `www`, and multi-label TLDs.

---

## 4. Maintenance Rules

1. **GitHub is authoritative.** This file mirrors it; edit both in the same PR.
2. **New issue:** add a row to the summary table, a detail section, and the GitHub link.
3. **Closed issue:** set `Status` to `CLOSED`, keep the section for history, and add
   the closing commit or PR.
4. **Severity change:** update both the summary table and the detail header.
5. **Do not** delete detail sections - append `CLOSED` so the audit trail survives.
