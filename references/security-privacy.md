# Security and privacy

## Hidden data
- Decide per role what it must never see (example: end users must never learn about the
  security simulations run against them — no component, weight, score, task, count or
  wording). Strip it in the API, not the UI, and keep an audit test listing every endpoint
  for that role.
- Scope the rule precisely: ordinary training content that mentions the topic is fine.

## Secrets
- The API never returns a secret: `*_secret_set` (bool) + `*_secret_last4`. One secret-field
  component for entering/replacing secrets.
- OAuth client secrets are stored hashed; show the plain secret only once after create or
  regenerate.
- Never print secrets in logs, chat, commits or screenshots; never read env files into tools.

## Auth / OAuth lessons
- When an auth library looks up clients by user provider, fix the clients' provider with a
  repair command — don't loosen config.
- Never add a generic guard to "fix" a lookup: it once enabled the password grant and bypassed
  the real login (2FA, directory login, lockouts).
- Logout and role revoke must kill **all** tokens, including those of third-party connector
  clients the library hides by default.
- Skip consent only for your own clients, not for anything the library calls "first party".
- Prefer an HttpOnly cookie session over tokens in URLs; swap a URL token for a cookie at once.

## URLs and input
- Navigate to server-supplied URLs only after a safe-URL check (http/https only, provider
  allow-list for auth URLs, validated `mailto:`).
- Fetching images for exports: http(s) only, no credentials, accept only `image/*`.
- Media served to another origin needs CORS headers on the media path.

## Tenancy
- Never trust a client-supplied tenant id; resolve the tenant from the host and scope every
  query, cache key, queue job and file path to it.
- Central templates: no tenant = global, a tenant = that tenant only; exported files carry no
  tenant ids.

## Working rules for the AI engineer
- Local stack only; production read-only unless asked in the current request.
- Never re-trigger actions that reach external systems while testing; reuse kept test data.
- Don't work around a blocked action; ask.
- Outside guides: OWASP Cheat Sheet Series, OWASP ASVS.
