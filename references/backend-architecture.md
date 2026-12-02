# Backend architecture

## 1. Shape of the product
- Apps: API backend, admin app, end-user portal, super-admin (central templates, licences).
  One repo per app as sub-repos of a parent repo, plus one root container-compose file that runs
  everything locally.
- Multi-tenant (choose the model in the research phase). Database per tenant worked well:
  central DB (tenants, templates, licences) + one DB per tenant, tenant resolved from the host.
- New API versions only where the old API is broken; otherwise new UI on the old API.

## 2. One response envelope, one error format
- Every API answers through one shared helper: `{status, message, data, version}`, shared
  status codes, one exception handler. Never a new envelope for a new app.
- Domain errors: one exception class + an error-code enum. Rate limits answer with the
  standard 429 + `Retry-After`.
- Before writing middleware, a request base, a resource or a helper, search for the existing one.

## 3. Rate limits
- Every limiter has its own name/key. An unnamed limit shared one per-user counter, so normal
  dashboard traffic used up a 10/min route and produced fake errors.

## 4. Scale and speed
- Target the biggest customer: design for 500k people per event/program.
- Lists that grow with people: server paging (max 100), search and filters in the query, total
  count. Figures: `GROUP BY` / `COUNT` in the database, never load all rows. Exports take the
  same filters and stream in chunks, never an id list.
- Every request < 4 s on the large demo dataset. Heavy sections are built by a background job,
  stored, and returned as `pending` until ready; the page shows loading and polls (~4 s).
  Per-row figures for big tables come from precomputed tables refreshed by jobs.
- Query trap: `OR` across two columns inside `NOT EXISTS` kills the plan — split into two checks.
- Keep a seeded load-test dataset (e.g. 200k attempts) and time endpoints against it.

## 5. Database
- Decide early whether the deployment can rely on foreign keys. If not: delete or detach
  children in code, check usage before delete, never treat an FK violation as "in use" (a
  unique-index violation is still a valid race signal).
- Some engines silently reuse an FK's index when a composite index starts with that column;
  the rollback must re-add the single index first and guard drops with existence checks. Test
  every migration with rollback → migrate on a test tenant.
- Evidence data is never deleted (status changes, not deletion screens).
- ORM trap: a custom accessor with the same name as a date cast returns a string — parse
  explicitly before date maths.
- Passwords: set through the model's own hashing path once; hashing twice locks users out.

## 6. Jobs, environment and containers
- Queue workers freeze environment variables at container start: an env change needs the
  container recreated; clearing config caches is not enough.
- Minimal base images may ship trimmed shell tools; GNU-only flags fail silently. Check the
  exit code of every shell-out.
- Tenant-scoped storage can hide request errors from the default log; read the response body
  or the tenant's own log.

## 7. Testing (after browser + owner approval)
- Run tests inside the app container so they use the right DB host and port.
- One shared tenant test DB ⇒ never run two suites at once; a flaky "Unknown database" on
  multi-folder runs → reset test DBs and retry once.
- Never run a seeder that truncates tables inside tests (truncate commits and renumbers ids);
  read the seeder's data instead.
- A shared cache in tests keeps rate-limit counters between tests; reset them.
- Every endpoint a restricted role can call gets a test proving hidden data is absent.
- Formatter/linter on changed files only.

## 8. Integrations
- Per-user OAuth for personal provider data (calendar, mail, meetings); the admin only enters
  the tenant's client id/secret. Server-to-server apps only where per-user is impossible.
- Durable binding tables + queued provider calls with revisions; never call providers inside
  the web request.
- Webhooks: log every call (headers, body, status, response) to a dated log and record the
  outcome per event (applied / rejected_auth / no_target).

## 9. Server-side documents (scheduled reports)
- Keep report pages as print-ready A4 HTML so a headless browser engine on the server can print
  them on a schedule. PDF libraries that can't run JavaScript can't draw the charts.
