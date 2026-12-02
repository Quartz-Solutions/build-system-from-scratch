# Definition of done

## New or changed screen
- [ ] Design gate passed: inspiration research (3+ linked references) → ASCII layout → added
      to the mockup → owner approved — all before code.
- [ ] Written plan listed every file created/changed before coding.
- [ ] Browser-checked and owner-approved BEFORE automated tests were written.
- [ ] Pattern taken from the design kit; shared components only; no new colours/sizes.
- [ ] Matches the approved mockup side by side (sections, order, density).
- [ ] Lists follow the reference table (one line per cell, toolbar order, saved views, row
      actions, modal add/edit, no horizontal scroll).
- [ ] Every input: label + translated example placeholder; pick-lists start empty.
- [ ] en + ar strings; RTL correct; dark mode correct; 390 / 768 / desktop checked.
- [ ] Loading, empty, filtered-empty, error states.
- [ ] No breadcrumb, no explainer card, every delete red, people shown with photos.
- [ ] Opened in the browser through the real path; console clean.

## New endpoint
- [ ] Shared response envelope and error codes; named rate limit.
- [ ] Paged/aggregated in SQL if it grows with people; < 4 s on the large dataset.
- [ ] Hidden-data audit test for restricted roles; feature test for the behaviour.
- [ ] No reliance on foreign keys; children cleaned in code.
- [ ] Formatter on changed files; tests run inside the container.

## Migration
- [ ] Rollback → migrate tested on the test tenant; drops guarded; FK index trap handled.

## Report / export
- [ ] Follows `reports.md`: cover, contents (2+ sections), numbered openers, flow, header/footer.
- [ ] Sections titled with intros in en + ar; filters show on the cover.
- [ ] Real PDF rendered and inspected; links and bookmarks counted; Arabic correct; nothing
      cut or ellipsed; charts complete.

## Ship
- [ ] Explicit paths staged; `git diff --cached` checked; owner identity; no AI trailer.
- [ ] Pushed; parent pointer bumped; ticket moved.
- [ ] Report to owner: changes, checks, hashes, what was not checked, open tasks.
- [ ] Any new owner rule written down (memory/skill) with why + how to apply.
