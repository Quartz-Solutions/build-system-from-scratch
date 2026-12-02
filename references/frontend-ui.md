# Frontend and UI

## 1. Design kit = the source of truth
- One HTML file (e.g. `docs/design-kit/index.html`, a tab per app + "Future components") that
  names, for every pattern, the real component and its path. Build screens only from it.
- A proposed pattern is tagged "Not built yet"; when a screen needs it, build it at the kit's
  path, then move its spec to the built tab.
- Never use a component the kit replaced (e.g. a provider picker → a connection card; any
  secret → a secret field). But don't swap agreed, working UI for a kit component the owner
  didn't ask for.
- Tokens: one primary scale (50…950), fonts served locally, one radius scale, one type scale
  with named uses. No new colours or pixel sizes in pages. (Lesson: an older app had 1,475
  hard-coded colours, 88 font sizes and 3 form systems — months of clean-up.)

## 2. Shared components
- Forms: one form system with scaffolded form and modal views. Never hand-built field grids.
- Inputs: the kit's input components only — no native `<input>`, `<select>`, `<button>`,
  `<table>`, raw `<img>` avatars or hand-rolled pills in screens.
- One data table, one chart set, one modal/confirm, shared user/audience pickers, shared
  empty/loading states.
- If components auto-register by file name, every component file name must be unique (a
  duplicate silently replaces the old one app-wide). Prefix feature components.
- People always shown with their photo through one component and one default avatar (the same
  one the API returns).

## 3. The list screen (copy one approved reference table)
- Lists are tables, never card lists. One table per list; several kinds → a Type column + filter.
- Card: header = 20px icon + title + row count (muted) + one-line subtitle.
- Toolbar: Search → Filter toggle + panel → Saved views → Export Excel (to an export history)
  → Add. Nothing else in the header.
- Rows: every cell one line, long text ellipsed, details (description, dates, who/when) in a
  hover tooltip. The table fits its card with no horizontal scroll.
- Row actions: edit + red delete (with its own confirm) + flat icon buttons with tooltips.
  No text buttons, no ⋮ menus.
- Status = small tonal label chip. Types/categories = icon + text.
- Add/Edit in a modal form; edit opens the same modal filled in.
- Lists that grow with people are server-paged (25/50/100, no "All"); short planning lists
  show all rows without a footer.
- A screen with 2+ tables: a section menu (icon, label, description, count) beside one table at
  a time, `?section=` in the URL, turning into chips on narrow widths.

## 4. Forms
- Visible label always; placeholder = example or format ("e.g. Secure Coding Workshop",
  "name@company.com"), translated, never "Enter X", never instead of the label.
- Helper text under the field for instructions that must stay visible.
- Validation timing chosen once per app (e.g. admin: on submit; portal: on blur when not
  empty, required on submit, clear as soon as valid). Error text says how to fix it.
- Don't disable submit because the form is incomplete. Right input type / inputmode /
  autocomplete.
- Settings forms: one card with sections (icon, title, one-line subtitle) separated by
  dividers; collapsible only above 3 sections; 2-column grid; paired language fields on one
  row; Active = one switch row; one sticky Cancel/Save bar from the shared form view.
- Inline "add new X" inside a picker: the embedded form must use the form id the modal passes,
  or the modal's Add button silently does nothing — check that a network request fires.

## 5. Dashboards and overview pages
- Only the module's own figures; group by real structure (departments, positions). No
  decoration cards the owner didn't ask for.
- Every card is clear about what its number is; the bar shows the ranked figure, secondary
  numbers as small text. A card with no data hides in exports.
- Style that sells in demos: KPI with sparkline and "▲ x% vs last period", donuts, ring
  gauges, funnels, colour icon tiles (one fixed colour per meaning), drawn SVG illustrations,
  page padding 16px, gaps 12px, little white space.
- No standalone explainer/"how this works" cards; short inline hints only.

## 6. Navigation
- Sidebar = the most used features only, grouped by job; Settings holds system settings only.
- No breadcrumbs (the shell header names the page).
- Never link into hidden/retired areas; send users to the page or wizard step that owns it now.
- Wizards: one card, stepper header, form sections, section menu for multi-part steps, sticky
  bar. The most common start path is the primary action.

## 7. Responsive, RTL, dark mode
- Check 390 / 768 / desktop. Side menus become chips; grids go to one column under ~560px;
  checkboxes/switches never shrink; action-bar buttons share the width on phones.
- RTL: logical properties (start/end, not left/right), arrows mirrored, emails/URLs `dir="ltr"`.
  Some RTL fonts lack weights — map missing weights explicitly.
- Scoped-CSS trap: a "global" wrapper around only part of a selector can compile into a bare
  attribute rule (e.g. `[dir=rtl]`) that styles the whole app. Check compiled CSS for RTL bugs.
- Dark mode on every screen; colours from tokens only.

## 8. i18n
- Every string in each language file under the feature's key; placeholders in their own
  group. Translate — an untranslated placeholder is a visible bug.
- A language switch must reach everything built from props (read through getters, not values
  copied once at setup).
- Backend text (emails, exports) in the backend's language files too.
