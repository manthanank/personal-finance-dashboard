# FinTrack Production Readiness Audit

- Repository: `manthanank/personal-finance-dashboard`
- Audited ref: `main`
- Audited commit: `45a15abbd58ec7f59d517e8c8769ca8b0acdd783` (2026-12-07)
- Audit branch: `audit/production-readiness`
- Audit date: 2026-12-22
- Method: GitHub source inspection, repository metadata, and latest GitHub Actions run metadata.
- Limitation: No local checkout, runtime execution, live Supabase project access, dependency vulnerability scan, or authenticated end-to-end test was performed. Findings are source-level unless explicitly noted.

## Executive decision

**Not production-ready for real financial data.** The current application is a polished demo/prototype with a Supabase schema and a CI workflow, but its application authentication, API data ownership, persistence model, and several user-facing security claims are not production-grade.

Do not connect real bank statements or real customer financial records until all P0 items below are fixed and tested.

## Verified repository facts

- Default branch: `main`; repository is public.
- The only branch returned by GitHub was `main`, and GitHub reports it is not protected.
- A GitHub Actions CI workflow exists. The latest observed run for commit `45a15ab` completed successfully on 2026-12-07. It runs `npm ci`, `npm test`, and `npm run build`.
- The current test file has two API smoke tests. It does not test authentication, tenant isolation, invalid payloads, CRUD persistence, RLS, or CSV edge cases.
- The project uses Next.js 15, React 19, TypeScript, Supabase JS, PapaParse, Recharts and Vitest.
- `.env.example` describes Supabase as optional and promises a local-storage fallback.

## Findings

### P0 — Block production use

#### P0-1: No real authentication/session enforcement
**Evidence:** `context/AuthContext.tsx` creates demo user objects, persists them in browser localStorage, restores a demo user when no session exists, and exposes client-side role switching. It does not establish or verify a Supabase Auth session.

**Impact:** Client-side identity and role values are mutable and cannot authorize access to financial records. The dashboard routes are not protected by a verified identity.

**Required remediation:**
- Replace simulated auth with Supabase Auth.
- Verify the authenticated user on the server for every private operation.
- Derive user identity from the verified session; never trust a client-supplied user ID.
- Add sign-in, sign-out, session refresh, password reset and protected-route behavior.
- Remove demo role switching from production builds.

#### P0-2: Transactions API uses shared in-memory data and has no server-side ownership boundary
**Evidence:** `app/api/transactions/route.ts` initializes module-global `serverTransactions` with demo records. GET starts from this shared array; POST mutates it; DELETE removes from it. The API does not authenticate requests. POST optionally accepts `body.userId`. DELETE accepts an ID and attempts deletion without first deriving/validating the current owner.

**Impact:** In-memory state is not durable or tenant-safe and behaves unpredictably across serverless instances/restarts. Requests can receive or mutate demo/shared state. Database writes may fail while the API still reports success.

**Required remediation:**
- Remove the module-global transaction store and all production demo-data fallbacks from API routes.
- Require a verified Supabase user for GET/POST/DELETE.
- Scope every database query by the authenticated user, in addition to RLS.
- Ignore client-provided `userId`; set `user_id` from the verified session.
- Return non-2xx errors when persistence fails; never claim success after a failed insert/delete.
- Add pagination, validated filters and bounded request sizes.

#### P0-3: Supabase client is a generic anonymous-key singleton
**Evidence:** `lib/supabase.ts` creates one `createClient(url, anonKey)` singleton. The transaction route uses it without forwarding or verifying a request user's auth session.

**Impact:** Database operations are not associated with a verified end-user session. RLS may reject operations, but errors are swallowed and the route silently falls back to demo/in-memory behavior. RLS cannot replace application-level authentication and correct session propagation.

**Required remediation:**
- Use the supported server-side Supabase client pattern with request cookies/session.
- Verify the session on the server.
- Keep any service-role client server-only and narrowly scoped; never expose its key.
- Treat RLS as defense in depth and test policies using at least two distinct authenticated users.

#### P0-4: Misleading security and sync claims in the UI
**Evidence:** Dashboard and settings display claims such as “Encrypted user session active”, “zero-knowledge data isolation”, “AES-256-GCM”, “Supabase RLS Enforced”, “Live Postgres Sync”, and simulated sync timing/actions. The inspected code does not implement or verify these controls. Settings also shows a placeholder API key and hardcoded profile details.

**Impact:** Users may be led to believe protections, encryption, cloud sync, or backups exist when the UI is only displaying static claims.

**Required remediation:**
- Remove all unverified security, encryption, RLS, sync and backup status claims.
- Render status only from a real server-verified health/status check.
- Replace hardcoded identity and API-key fields with actual account settings or remove them.
- Do not store third-party API secrets in localStorage.

### P1 — Required before a real customer launch

#### P1-1: Budgets, subscriptions, analytics and settings are predominantly local/demo state
**Evidence:** Dashboard, transactions, budgets and analytics pages read/write localStorage and initialize from `lib/mock-data.ts`. Budgets and subscriptions have no inspected authenticated persistence routes. Analytics uses hardcoded `HISTORICAL_CASH_FLOW`.

**Impact:** Data is device/browser-specific, can diverge between pages, can be lost, and analytics may combine user-entered transactions with static historical data.

**Required remediation:** Establish PostgreSQL as the source of truth for transactions, budgets, subscriptions and preferences. Use a consistent data-access layer and explicit loading/error/empty states. Clearly isolate any demo mode from production.

#### P1-2: API request validation and abuse controls are missing
**Evidence:** Transactions and AI advisor routes parse arbitrary JSON without a schema, request-size limit, rate limiting or comprehensive field validation. Amount/type/date values are not strictly validated. The AI advisor accepts transaction, budget and subscription arrays directly from the caller.

**Impact:** Malformed or oversized requests, invalid financial values, expensive requests and spoofed analytics are possible.

**Required remediation:** Add Zod schemas, numeric/date bounds, body-size limits, rate limiting, consistent error handling and structured logging. For financial analysis, load trusted data server-side rather than accepting the ledger from the browser.

#### P1-3: AI advisor is a client-input-driven heuristic, not a secure AI service
**Evidence:** `app/api/ai-advisor/route.ts` passes client-supplied arrays to `getFinancialAIAnalysis`. `lib/ai-finance.ts` uses keyword matching and deterministic calculations; no model provider is called.

**Impact:** The feature is misrepresented as AI and its output can be manipulated by supplied data. The route has no verified user context.

**Required remediation:** Rename it as rule-based insights or implement a properly secured provider integration. Always load the caller's own records server-side, validate prompts, apply rate limits, and clearly label limitations. Do not present generalized financial heuristics as personalized professional advice.

#### P1-4: CSV import accepts invalid and ambiguous records
**Evidence:** `components/CsvImportModal.tsx` maps rows with permissive fallbacks, substitutes an amount of 10 for invalid/zero amounts, supplies a default date and description, and does not establish duplicate detection or robust date/amount validation.

**Impact:** Incorrect financial records can be silently imported. Common bank CSV formats and negative-amount conventions can be misinterpreted.

**Required remediation:** Validate file size/type, headers, dates, currency and finite non-zero amounts; preserve source rows; show row-level errors and a preview; require explicit confirmation; detect duplicates using a stable import fingerprint; never invent an amount for an invalid row.

#### P1-5: CSV export is vulnerable to spreadsheet formula injection
**Evidence:** The transactions export writes user-controlled description/category/payment-method values into CSV cells. Quoting and escaping CSV delimiters alone do not neutralize spreadsheet formulas beginning with characters such as `=`, `+`, `-` or `@`.

**Impact:** Opening an exported file in spreadsheet software may evaluate attacker-controlled cell formulas.

**Required remediation:** Neutralize formula-leading cell values according to a documented CSV export policy and test malicious values.

#### P1-6: Database policies and schema need a migration-grade review
**Evidence:** `supabase/schema.sql` enables RLS and adds basic per-user policies, but it is a one-off schema script rather than an observed versioned migration workflow. Profiles have no insert policy or profile-creation trigger in the inspected SQL. There are no explicit constraints for positive transaction amounts, currency, or transaction ownership invariants beyond the user FK and RLS.

**Impact:** New-user provisioning may be incomplete; environments can drift; important financial invariants are left to application code.

**Required remediation:**
- Move schema changes into ordered Supabase migrations.
- Add safe profile provisioning (trigger or trusted server-side flow).
- Define and test policies for SELECT/INSERT/UPDATE/DELETE, including WITH CHECK behavior.
- Add constraints for amounts, supported transaction types, currency codes and date ranges.
- Add updated_at triggers and indexes based on real query patterns.
- Test cross-user reads and writes using two authenticated test accounts.

#### P1-7: Settings and account export are not real account operations
**Evidence:** `app/settings/page.tsx` uses hardcoded profile values, static security indicators, placeholder API key text, and exports a fabricated summary rather than the user's actual complete financial records. “Force Full Sync” only shows a toast; reset only removes one localStorage key.

**Impact:** Users may believe their records were backed up, synchronized or reset when no such operation occurred.

**Required remediation:** Remove fake actions; implement real server-backed preferences, full export with clear scope, and an explicit, confirmed account-data reset/delete flow.

### P2 — Quality and operational improvements

- CI currently tests and builds, but does not run a dedicated TypeScript `tsc --noEmit`, lint, dependency audit, secret scan or security test suite.
- Existing tests are smoke tests and do not cover the application's highest-risk paths.
- The repository's only observed branch is `main`, which is unprotected. Add branch protection/rules requiring CI and review before merging.
- Add Playwright end-to-end tests and unit tests for money calculations, CSV parsing, imports/exports and authorization.
- Add structured server logging, error monitoring and health checks. Avoid logging financial payloads or secrets.
- Add API timeouts and clear live-vs-fallback source metadata to `app/api/market-rates/route.ts`. Fiat rates are static snapshots even when the endpoint labels the response as live crypto ticker data.
- Review accessibility, form validation, pagination and loading/error/empty states across the UI.
- Revoke object URLs after downloads and ensure exported CSV values are safely encoded.
- Verify the production deployment configuration and domain/metadata values against the actual deployment.

## Remediation order

1. P0-1 through P0-4: authentication, server-side authorization, tenant isolation, truthful security UI.
2. P1-6: migration and RLS hardening.
3. P1-1 through P1-5 and P1-7: persistence, validation, AI behavior, import/export and settings.
4. P2: automated security/testing gates, branch protection, observability and UX.
5. Perform a production acceptance test with two separate accounts and confirm no cross-account access.

## Acceptance criteria for production

- Anonymous users cannot access private pages or financial APIs.
- User A cannot read, insert, update or delete User B's records through any API or direct Supabase request.
- No private financial data is stored in shared module memory or seeded into production API responses.
- All successful mutations are durably committed; failed writes return errors and are not represented as successful.
- Transactions, budgets, subscriptions and analytics are based on the same authenticated database records.
- CSV import rejects invalid values without inventing data; export neutralizes spreadsheet formulas.
- AI insights only use the authenticated user's server-loaded data and are described accurately.
- CI runs typecheck, lint, unit tests, authorization integration tests, dependency/security checks and production build.
- No unverified security, encryption, sync or backup status is shown.
- A documented backup/restore and incident-response procedure exists.

## Next audit tasks

- Inspect every remaining component and page for unsafe state assumptions, fake controls and accessibility defects.
- Review the complete dependency lockfile and advisories.
- Inspect all SQL policies with two-user test cases.
- Run the application build, typecheck, lint and tests in a local checkout.
- Inspect deployment settings and production environment configuration (without exposing secret values).
