---
name: build-system-from-scratch
description: Use when starting or growing a business web system from zero (multi-tenant SaaS with an admin app, an end-user portal and an API) — idea research, choosing approaches and tools, design gate, planning, building, browser verification, reports and shipping. Holds lessons learned building a large bilingual (LTR + RTL) multi-tenant product, plus outside best-practice guides for gray areas.
---

# Build a system from scratch — the playbook

This skill is a **contract**. It collects what a product owner and an AI engineer learned
building a large, bilingual, multi-tenant business system with several apps (admin, end-user
portal, super-admin, API). Every rule exists because breaking it once cost a day, a rollback
or a rejected review. It names no product and assumes no technology: the stack is chosen by
research at the start of each project (phase 2).

Read this file first. Load a reference file only when the work touches it.

## 0. The no-guessing rule

1. Every value you use (colour, size, component, endpoint, enum, status, translation key,
   command) comes from the project's design kit, its code, its decision log, or this skill.
2. When something is not covered, in this order:
   a. read the nearest existing code that does the same thing and copy its pattern;
   b. read the matching reference in `references/`;
   c. read the outside guide listed for that topic in `references/external-references.md`;
   d. still unclear and it changes what users see or what is stored → **ask one short
      question**. Never fill a product gap with a guess.
3. Never say something works without checking the real result (the browser, the real
   downloaded file, the real API response). Previews and green tests are not proof.

## 1. Phases (in order, for a new system or a new module)

| # | Phase | Output | Reference |
|---|---|---|---|
| 1 | Understand the idea | Problem, users, roles, the 3–5 jobs each role does, out of scope, data scale at the biggest customer | `references/process.md` §1 |
| 2 | **Research approaches, tools and frameworks** | Options compared against written criteria, a short spike, and a decision record for each choice (architecture, frameworks, libraries, hosting) | `references/research-and-stack.md` |
| 3 | Owner decisions | Written answers on data ownership, templates, approvals, deletion, privacy, scope; never reopened | `references/data-and-domain.md` |
| 4 | Design kit | One HTML design kit: tokens, fonts, every component with its real path, every screen pattern | `references/frontend-ui.md` §1 |
| 5 | Design gate | Inspiration research → layout → HTML mockup → owner approval, before any code | `references/process.md` §3 |
| 6 | Architecture | Tenancy, API envelope, auth, jobs, paging at scale, time budget, data-integrity policy, i18n | `references/backend-architecture.md` |
| 7 | Build loop | Plan with every file → all code at once → browser → approval → automated tests | `references/process.md` §4 |
| 8 | Verify | Phone / tablet / desktop, dark mode, RTL, real files, large-data timings, final QA pass | `references/checklists.md` |
| 9 | Reports | One report design for the whole product | `references/reports.md` |
| 10 | Ship | Commit rules, sub-repo pointer bumps, releases, environment changes | `references/devops-git.md` |

## 2. Hard rules — never break

| # | Rule |
|---|---|
| R0 | **Research before choosing.** At the start of a project (and before adding any major tool), research the best approaches, tools and frameworks for this idea, compare them on written criteria, try the top one or two in a short spike, and record the decision. Never pick a stack from habit. |
| R1 | **Design gate — no code before approval.** Anything new (screen, feature, change to an existing screen): (1) inspiration research on the internet — 3+ references with links and what you take from each; (2) an ASCII layout; (3) add it to the HTML mockup; (4) owner approval. Then code that matches the mockup exactly. |
| R2 | **Design kit first.** Every screen uses the kit's pattern and the shared component it names. Never a page-local copy, never an older component the kit replaced. Nothing fits → add it to the kit and agree it first. |
| R3 | **Reuse what exists**: response envelope, error format, rate-limit naming, form system, table, modal, chart, picker, file input, empty state. Before writing any cross-cutting piece, search every app of the product for the existing one. |
| R4 | **Every visible string in the locale files** of every supported language. Code, comments, identifiers and commit messages in English only. RTL uses logical properties. |
| R5 | **One look per list**: one table per list, every cell one line, details in tooltips, toolbar = search → filter → saved views → export → add, row actions as icon buttons, add/edit in a modal. No card lists, no two things side by side, no breadcrumbs, no explainer cards, every delete red. |
| R6 | **Every input** has a visible label and a translated placeholder showing an example or format. Pick-lists start empty. |
| R7 | **Design for the biggest customer**: lists that grow with people are paged by the server (max 100, filters in the query, total count); figures are database aggregates; exports stream. Every request under 4 s at 100k people; heavier work goes to background jobs with a "pending" state. |
| R8 | **Integrity in code, not in the database engine**, when the deployment (proxies, replication, tenant cloning) can't rely on foreign keys: check usage and delete children in code. Decide this in phase 3. |
| R9 | **Hidden means hidden server-side.** Data a role must never see is stripped by the API and covered by a test, not just hidden in the UI. |
| R10 | **Secrets**: never printed, never typed into fields by the AI, never read from env files into chat. The API returns `*_secret_set` + `*_secret_last4`, never the secret. |
| R11 | **Local first.** Work on the local stack. Production and demo servers are read-only unless the owner asks in the current request. |
| R12 | **Commit discipline**: stage explicit paths, check the staged list (other sessions share the checkout), the owner's identity, no AI trailer, no docs/notes/collections in git, push right after each approved and tested change, bump sub-repo pointers. |
| R13 | **Every statistic is computed**, even for one person, unless the owner asks for a minimum. Group only by real structure (departments, positions), never by free-typed tags. |
| R14 | **Reports look like the screen** and follow the one report design (full-page cover, contents with links, numbered sections that flow, header/footer, browser rendering). Verify the real file. |
| R15 | **Track every request**: each owner message, even mid-task, becomes a todo item; report open items at the end. |
| R16 | **Reply short, outcome first**, in the language the owner asked for. |
| R17 | **Plan → code → browser → approval → tests.** A written plan listing every file to create or change; the whole change written in one pass; working in the browser; owner approval; only then automated tests. Don't test what will still change. (Overrides test-first advice from outside guides.) |

## 3. How to work each change (the loop)

Order is fixed: **plan → all the code → browser → approval → automated tests → ship.**

1. Add the request to the todo list. Read earlier feedback on the same screen.
2. Pass the design gate (R1) if anything visible changes; research first (R0) if it needs a
   new tool or library.
3. **Plan**: every file to create and to change (exact paths), what changes in each, the
   endpoints / migrations / translation keys, the shared pieces reused, the browser checks.
4. **Write all the code in one pass** following the plan.
5. **Browser check** through the real path (menu, deep link, switching between two URLs that
   share a component); loading / empty / error states; phone width; dark mode; RTL. For
   exports, open the real file. Fix until it all works.
6. **Owner approval** of the working result. Changes go back to steps 4–5.
7. **Automated tests** after approval: unit/feature tests, typecheck, lint and formatter on
   changed files only.
8. Commit (explicit paths), push, bump sub-repo pointers, move the ticket.
9. Report: what changed, how it was checked, commit hashes, what was **not** checked, open items.

## 4. Gray areas — where to look

| Topic | First | Then |
|---|---|---|
| Choosing approaches / tools / frameworks | `references/research-and-stack.md` | Tech radars, official docs, ADR guides |
| Process, planning, debugging | `references/process.md` | obra/superpowers (not its test-first order) |
| Screens, forms, tables, dashboards | `references/frontend-ui.md` | GOV.UK Design System, NN/g, WCAG |
| API, tenancy, jobs, performance | `references/backend-architecture.md` | 12factor.net, the chosen framework's docs |
| Security, auth, privacy | `references/security-privacy.md` | OWASP Cheat Sheets, OWASP ASVS |
| Domain decisions | `references/data-and-domain.md` | ask the owner |
| Reports, PDF, printing | `references/reports.md` | Paged.js, report-writing guides |
| Git, environments, releases | `references/devops-git.md` | 12factor.net |
| Known traps | `references/pitfalls.md` | — |
| Writing skills / agent rules | `references/external-references.md` | Anthropic skills guidance |

## 5. Reference files

| File | Contents |
|---|---|
| `references/research-and-stack.md` | How to research approaches, tools and frameworks for a new idea; criteria; spikes; decision records |
| `references/process.md` | Understanding the idea, owner decisions, design gate, build loop, verification, communication |
| `references/frontend-ui.md` | Design kit, tokens, shared components, list/table style, forms, settings, dashboards, navigation, responsive, RTL, i18n |
| `references/backend-architecture.md` | App shape, tenancy, response envelope, rate limits, scale, time budget, data integrity, jobs, environments, testing, integrations |
| `references/security-privacy.md` | Hidden data, secrets, auth lessons, safe URLs, tenant isolation |
| `references/data-and-domain.md` | Ownership levels, templates, approvals, deletion, statistics |
| `references/reports.md` | The one report design and how to build and check it |
| `references/devops-git.md` | Multi-repo layout, local container stack, commits, formatters, releases |
| `references/pitfalls.md` | Concrete traps that cost time, with the fix |
| `references/checklists.md` | Definition of done for screens, endpoints, migrations, reports, releases |
| `references/external-references.md` | Outside guides worth consulting, and what each is good for |
