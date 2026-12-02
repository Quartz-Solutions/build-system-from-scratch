# Reports (PDF / Word / PowerPoint) — one report design

Every report in every app looks and behaves the same. The owner approved this shape after
several rounds; build new reports to it, don't invent another layout.

## 1. What a report contains, in this order

### Page 1 — full-page cover
- Whole page in the brand colour, two soft rings as decoration, white text, the product font.
- Top: the logo from settings (a light wordmark placed straight on the colour; initials tile if
  missing) on the start side, the favicon in a small white tile on the end side.
- Lower part: a small kind label ("Report"), the title (big, bold), a subtitle = the filters
  in use joined with " · " ("All periods · All programs").
- A glass panel (white 10–12% fill, white 20% border, 16px radius) with:
  - the filters as label/value pairs in two columns (Period, Program, …);
  - "Prepared by": the current user's photo (default avatar if none), name, position · department;
  - a footer line: "Internal — for management · <date>" and the company email (`dir="ltr"`).
- Every label, logo, icon and email comes from settings and the user profile — never hard-coded.

### Page 2 — contents (2+ sections)
- Heading "Contents" with a 2px brand rule under it.
- One row per section: brand number "01", bold title, one-line intro, the start page at the end
  side, thin dividers. In the PDF each row links to its page and each section is a bookmark.

### Every page after the cover
- Running header: favicon + company name (brand colour, bold) | **title** · filters; divider.
- Footer on one line: "title · company · date" (ellipsis if long) | "Page x of y"; divider.

### Sections
- Each opens with a 2px brand rule, a big brand number "01", a bold title and a one-line intro.
  Titles stand alone; the intro says what the reader learns there.
- The opener never sits alone at the bottom of a page — it moves with its first block.
- Sections **flow on**; a page is cut only where the next block doesn't fit.
- Blocks move whole: one row of cards is one block. A table — or a grid drawn as a table
  (heatmaps) — splits by rows across pages with its header repeated.
- Only the last page may be short.

## 2. Paper rules
- Same cards, charts, colours and fonts as the screen — real components, not redraws.
- No buttons (except toggle groups that label what is shown), no row actions, no "View all".
- Nothing scrolls: a box that scrolls on screen prints all its content, zoomed to the width;
  max-height lists grow.
- No ellipsis in a report label: a narrow stacked bar shows colours only, with a legend under it
  (dot + full label + count).
- A narrow chart grows to its card (height capped ~340px); charts are captured only after their
  animation has finished.
- A card with no data is hidden, never printed empty.
- RTL pages, locale dates, emails/URLs `dir="ltr"`.

## 3. How to build it
- Each screen marks its report sections with data attributes (section, title, intro — strings in
  the locale files) and its filters (value + label) so the cover can show them.
- A shared engine lays the sections onto fixed A4 sheets (794×1123 CSS px), adds the cover,
  contents, header, footer and page numbers, and records where each contents row and section
  opener sits (for PDF links and bookmarks).
- **Let a real browser engine draw each sheet** (a DOM-to-image library that uses the browser,
  or a headless browser on the server). Never a canvas re-implementation of CSS: it broke
  joined (Arabic) letters, painted shadows as grey boxes, mis-placed RTL pages and used the
  wrong viewport width.
- Keep the sheets as plain print-ready HTML (`break-after: page`, in-page `#anchor` links) so the
  server can print the same report on a schedule.

## 4. Checking a report
- Open the preview, then build the real file and look at every page (render pages to images,
  e.g. `pdftoppm -r 80 -png`). A preview that looks right is not proof.
- Check: cover filled, contents page numbers right, every section opener present, nothing cut
  or ellipsed, footer on one line, RTL text joined correctly, charts complete.
- In the PDF: count link annotations (= contents rows) and outline titles (= sections).
- Don't save test files to the owner's disk; intercept the file in the page.

## 5. Lessons that cost time
- The file differed from the preview twice (different viewport width, then canvas rendering).
- Cross-origin images need CORS on the media path; a cached non-CORS copy needs a reload fetch.
- A capture option that sets a background painted over the cover.
- Charts copied mid-animation came out half drawn.
- Labels captured once at setup didn't follow a language switch.

## 6. Research behind the design
Executive summary first; contents whose headings stand alone; action titles (pyramid
principle); one idea per block; controlled whitespace; heading kept with its next block;
running header/footer; bookmarks and in-document links.
