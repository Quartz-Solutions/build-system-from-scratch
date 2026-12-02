# Research approaches, tools and frameworks (project start)

Take the idea, then research what the best approach and tools are **for this idea** — never
reuse the last project's stack by habit. Do this at the start of a project and again before
adding any major tool or library later.

## 1. Frame the idea first
Write one page:
- the problem, the users and roles, the main jobs;
- scale: users per customer, rows per year, peak requests, file sizes;
- constraints: languages and RTL, offline needs, hosting (cloud / on-premise / customer
  servers), compliance and data residency, integrations (identity, mail, calendar, payment),
  budget, team skills, timeline;
- what must be true in 2–3 years (multi-tenant? white-label? mobile? scheduled reports?).

## 2. Research the approach before the tools
Search for how others solved the same kind of product:
- architecture options (monolith with modules, services, serverless; single DB vs database per
  tenant vs shared schema; server-rendered vs SPA vs hybrid; API style);
- real products in the domain, open-source projects on GitHub doing similar things, case
  studies and post-mortems ("we moved from X to Y because…");
- the hard parts of this idea (scale, real-time, reporting, offline, RTL, security) and how
  others handled each one.

Pick the approach first, then the tools that fit it.

## 3. Research the tools and frameworks
For each layer (backend, admin UI, end-user UI, database, queue/jobs, cache, search, file
storage, auth, reporting/PDF, email, infra), list 2–4 candidates and compare on written criteria:

| Criterion | Questions |
|---|---|
| Fit | Does it solve the hard parts of this idea natively (tenancy, RTL, charts, printing, real-time)? |
| Maturity | Age, release cadence, last release, breaking-change history, LTS policy |
| Community | GitHub activity, open issues trend, answers available, maintainers (one person or an org?) |
| Ecosystem | Libraries for auth, forms, tables, charts, i18n, testing; component kits with RTL + dark mode |
| Performance | Benchmarks for your scale; known limits |
| Security | Track record, security policy, how fast CVEs are fixed |
| Licence and cost | Licence type, paid tiers, vendor lock-in |
| Team | Can the team (and an AI assistant) work fast in it? Docs quality? |
| Operations | Runs in containers, local dev parity, hosting options, monitoring |

Sources: official docs, GitHub (stars trend, commits, issues, releases), ThoughtWorks
Technology Radar, State of JS / Stack Overflow developer surveys, roadmap.sh, framework
comparison write-ups, security advisories. Prefer primary sources over blog opinions.

## 4. Spike, then decide
- Build a 1–2 day spike with the top one or two options covering the riskiest parts (e.g. a
  tenant switch, an RTL form, a big paged table, a PDF of a chart page).
- Write an **Architecture Decision Record** per choice: context, options, criteria scores,
  decision, consequences, when to revisit. Keep ADRs in the repo.
- Show the owner the recommendation with the comparison in one page; get the "ok".

## 5. Choices that earlier projects taught us to make explicitly
- One response envelope and error format for every API, decided on day one.
- Tenancy model (database per tenant made isolation and backups simple; it needs tooling for
  migrations across tenants and for test databases).
- Whether the database can rely on foreign keys in the target deployment.
- One component kit per app with RTL and dark mode built in; one form system; one table; one
  chart library — chosen once, used everywhere.
- A report/PDF path that renders the real page in a browser engine (client and server), so
  scheduled reports can be produced later.
- Containerised local stack from day one; dev/prod parity.
- Background jobs and precomputed figures planned for the biggest customer.

## 6. Keep researching during the project
Before adding any new library or integration: same steps in small (candidates, criteria,
official docs, short spike, a note in the decision log). For integrations (identity providers,
mail, calendars, meetings): read the official docs first, write the plan, get it reviewed by a
second engineer or model, then code.
