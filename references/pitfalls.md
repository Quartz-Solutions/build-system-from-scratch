# Pitfalls that cost real time (symptom → cause → fix)

| Symptom | Cause | Fix |
|---|---|---|
| CSV import marks every row "failed" | Trimmed shell tools lacked a GNU flag; exit code not checked | Portable flags; check every shell-out's exit code |
| Emails keep the old link after an env change | Queue worker froze env at container start | Recreate the container |
| Random errors on one route | Unnamed rate limit shared one key per user | Name every limiter |
| Unrelated page crashes after adding a component | Auto-registration by file name; a duplicate name replaced the old one | Unique, prefixed names; restart dev server |
| "fn is not a function" with a correct import | Stale dev compile | Check served module; restart dev container |
| Odd shadow on every RTL input | Scoped "global" selector compiled into a bare `[dir=rtl]` rule | Write `[dir='rtl'] .x`; check compiled CSS |
| Date method called on a string | Custom accessor shadowed the date cast | Parse explicitly |
| Migration rollback fails on an index | The engine reused an FK's index for a composite one | Re-add single index on rollback; guard drops |
| Tests pass alone, fail together | Truncating seeder in tests; shared test DB; parallel runs | No truncating seeders in tests; one suite at a time; reset DBs |
| Login bypass risk after an auth "fix" | A generic guard enabled the password grant | Never add it; repair clients properly |
| Inline "Add new" modal does nothing | Embedded form ignored the passed form id | Accept and bind the id; verify a request fires |
| Main broken after a push | Commit swept another session's staged deletion | Check the staged list before every commit |
| Hundreds of files changed by the formatter | Directory-wide run on an unclean repo | Format changed files only |
| A page took 4 minutes | Per-row figures computed in the request | Background job + stored figures + pending state |
| A table loaded 10,000 rows | Client-side list for a people-sized list | Server paging, filters in the query, total count |
| File differed from the preview | Renderer used another viewport width | Let the browser draw at the live width |
| Grey boxes in PDF cards | Canvas renderer painted zero-size shadows | Browser rendering; no shadows on paper |
| Broken joined letters (Arabic) in PDF | Canvas renderer shaped text letter by letter | Browser rendering |
| White cover page | A capture background option painted over it | Let each sheet paint its own background |
| Half-drawn chart in PDF | Copied mid-animation | Wait until chart shapes stop changing |
| Table cut in PDF | It scrolled on screen | Expand / zoom scroll boxes on paper |
| Logo missing in export | No CORS on media + cached non-CORS copy | CORS header on media; refetch with reload |
| Title stayed in the old language | Props captured once at setup | Read through getters |
| Native dropdown/date input rejected by owner | Not the design-system components | Use the kit's inputs |
| `[object Object]` instead of an icon | SVG imported as a component instead of a URL | Import it as a URL |
| Design-tool shapes missing | Shapes land only on the open page; waits froze the plugin | Open the page in one call, draw in the next; no sleeps |
