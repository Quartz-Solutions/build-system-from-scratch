# Data and domain decisions

These are real decisions from an earlier project, kept as worked examples of the questions every system must answer.

## Ownership levels
- A **program** is only an umbrella (name, vision, owner, timeframe, reporting level). The
  **campaign** owns the real work: goals, obligations, audiences, topics, schedule. The schema
  carried both ids on child tables and the model docblock suggested the parent owned them —
  read the domain, not the schema.
- OKRs: goals at program level (name only) → an objective belongs to ONE campaign → KPIs
  inherit the objective's campaign. Objective progress = sum or weighted average of children
  only. Weight is a free number with a note of what siblings leave.

## Templates
- Templates live centrally (super-admin), versioned, imported/exported as JSON, global or
  per-tenant. "Save as template" from a tenant's own item. Templates are portable: no tenant
  ids, empty slots for people/measurements filled after "Use template".
- Imported plans use **relative dates** (offsets from start), never pinned calendar dates.
- Scratch path is primary; a scratch plan starts empty (no default content).

## Approvals
- Approve item by item (details, audience, each session, certificate, each measurement), each
  with its approver (owner by default). Editing after publish keeps it live; only changed items
  go back to pending. Don't bolt old stage-gates back on.

## Deletion and evidence
- Evidence data is never deleted; no retention/deletion settings screens.
- Customers/external parties: record-only activities are reported, never sent.

## Statistics
- Compute every figure even for one person (no minimum group size, even anonymous surveys —
  owner accepted).
- Group only by real org structure; never by free-typed tags.
- Check numbers for sanity before shipping (a "median time to respond" of 529 hours or "7,459
  minutes against 15 allowed" means a unit or population bug). Don't mix populations in one
  card (invited vs attempts).

## Events / integrations scope examples
- Events may stand alone or belong to a campaign; when created inside a program, ask basic
  info only and finish in the full wizard.
- Gamification can exist in the backend and still be hidden from users by decision.
