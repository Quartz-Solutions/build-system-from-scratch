# Process — from idea to shipped screen

## 1. Discovery (before any design)
- Write down: who uses it (roles), the 3–5 jobs each role comes to do, what is out of scope,
  and the **largest data size** (people per customer, rows per year). Lesson: a list
  was built for 300 invitations; real events invite 500,000 employees.
- Find what already exists in the product that does something similar (another app, another
  module, an older API). Most "new" needs are already half-solved somewhere.
- Separate the problem from the solution: the owner often asks for a screen; ask what
  decision the screen should help them make.

## 2. Owner decisions
- When a question changes what is stored or what users see, ask once, record the answer
  (date + words), and never reopen it. Keep a decision log per module.
- Typical decisions to settle early: who owns each kind of data (top level vs child level),
  can data be deleted, are templates global or per customer, who approves what, what each role
  must never see, which integrations are in or out, scale target, languages.
- Scope shrinks during a phase. Keep a "not this phase" list so you don't rebuild dropped items.

## 3. Design before code — the mandatory gate

Every new thing — new screen, new feature, or a change to an existing screen — passes these
four steps in order. No step is skipped, and no code is written before step 4.

1. **Inspiration research (internet).** Look at 3+ references: a real product that solves the
   same job, a design gallery (Dribbble, Behance, Mobbin), and a design system (GOV.UK,
   Material, the project's own kit). Write down each link and what you take from it. Never
   copy a design or its assets.
2. **Layout.** An ASCII sketch of the screen (sections, order, what each shows), sent to the
   owner with the references.
3. **Mockup.** Add the screen or change to the HTML mockup of the system (extend the existing
   mockup; start a new one only for a new module). It must look like the real app shell, use
   only fields the API has or will have, and be bilingual.
4. **Approval.** The owner reviews the mockup and says "ok". Changes they ask for go back into
   the mockup, not into code.

Then code — matching the approved mockup exactly. A small, clear bug fix that changes no
layout can skip the gate; anything the owner will see as different cannot.

Details:
- **Inspiration process** for any new screen: look at 3+ references (a real product, a design
  gallery, a design system), list what you take from each, draw an ASCII layout, wait for "ok".
  Never copy a design or its assets.
- **HTML mockup**: a static, clickable mockup of the whole module (every screen, drawer and
  modal reachable by URL), served locally (e.g. `python3 -m http.server 5190`), outside git.
  Use only fields the API has or will have. Bilingual from day one.
- The owner approves the mockup; then the real pages copy it exactly (sections, order,
  density, visuals) using the shared components. Put mockup and real page side by side.
- For forms and flows, design iterations happen on the mockup/canvas only, no code until approved.
- Owners show screens to clients: first impression matters (dense, visual, "wow"), but every
  number must be real and clear about what it counts.

## 4. Build loop

The owner's order, binding: **plan → all the code → browser → approval → automated tests.**

1. **Plan first.** A written plan with every file to create and every file to change (exact
   paths), what changes in each, new endpoints, migrations, i18n keys, the shared components
   reused, and the browser checks. Show it when the change is big.
2. **Write all the code at once** from the plan — not file by file with tests in between.
3. **Browser.** Make everything work in the browser (real flow, states, widths, dark, RTL).
4. **Approval.** The owner sees it working and approves. Changes loop back to 2–3.
5. **Then automated tests** (feature/unit tests, typecheck, lint on changed files). Writing
   tests before the owner approves wastes time on code that will change.
6. Commit, push, bump, report.

Notes:
- Work on `main` in each repo; no per-task branches (switching branches under a running dev
  server breaks it). Small slices, each verified and pushed.
- Once the plan exists, **build** — don't spend hours orchestrating research/plan/check agents
  for work that is just "call the tools". Speed matters to the owner.
- Default inline work. Use helpers/subagents only when the owner asks, or for a final
  independent senior-QA pass (functional + non-functional) at the end of a build.
- For integrations (OAuth, meetings, mail, external APIs): read the official docs first,
  write the plan, get it reviewed by a second model/engineer, then code. "No surprises."
- For a bug: reproduce, find the root cause (not the symptom), fix, prove with the real
  output. Never claim a fix from a preview when the owner's complaint was the downloaded file.

## 5. Verification
- Browser: the real flow, phone (390), tablet (768), desktop, dark mode, Arabic/RTL, loading,
  empty, error. Tables: `scrollWidth <= clientWidth` (no horizontal scrollbar).
- Files: open the produced PDF/Word/Excel. Render PDF pages (`pdftoppm -r 80 -png`) and look.
- Performance: time new endpoints on the large demo dataset (e.g. 100k people) — under 4 s.
- Tests: run only inside the app container; never two suites at once on a shared test DB.
- Don't save test downloads to the owner's disk; intercept the blob in the page instead.
- Don't overlay test UIs on the owner's screen (they rejected an iframe overlay); inspect
  in-page or render images to your own scratch folder.

## 6. Communication
- One short status line when silent for a while ("checking the PDF now").
- Final report: what changed, how it was verified, commit hashes, what was NOT verified,
  open tasks. Outcome first. No essays.
- Every owner message — even mid-task — goes on the todo list; nothing gets lost.
- When the owner is frustrated it is usually a repeated mistake: find the rule you broke,
  write it down (memory/skill), and fix it everywhere, not just on the one screen.

## 7. Keep the knowledge
- Every correction from the owner becomes a written rule with **why** and **how to apply**
  (memory file or a skill reference). Update the rule when the code changes.
- Keep a feedback log per product area: what was said, what was changed, open items.
