# DevOps and git

## Repos
- One parent repo with each app as a sub-repo. Work on `main` everywhere. After pushing a
  sub-repo: stage it in the parent, commit `chore: bump <app> for <change>`, push.
- Commit as the owner's configured identity; no AI co-author trailer (owner's rule).
- Stage explicit paths only; check the staged list first — other sessions stage work in the
  same checkout. Never amend after push; fix with a new commit.
- Never commit docs, READMEs, notes, API collections or scratch data in product repos — code,
  tests, migrations, seeders and locale files only.
- Commit messages: `feat|fix|chore|refactor|test: <what and why>`, English only.
- Push right after each approved and tested change; move the ticket.

## Local container stack
- One root compose project runs everything (API, database, cache, every front-end dev server).
  Install packages **inside** the dev container with the container's package-manager store,
  never on the host (different versions, different store).
- After moving the repo folder, recreate containers (stale bind mounts).
- A dev server serving a stale compile ("function is not a function" with a correct import):
  check the served module, restart the dev container. Same after renaming components or
  switching branches.
- Env changes need queue-worker containers recreated.

## Quality tools
- Formatter/linter on changed files only (an unclean repo churns hundreds of files on a full
  run). If far more files changed than you edited, revert the churn.
- Typecheck with the project's script (a root config that only lists references checks nothing).

## Releases and servers
- Releases publish a built bundle to a licence/update server with a special-permission key;
  upload limits live in several layers (validation rule, runtime config, web server, proxy) —
  raise all of them together.
- Demo/production servers: read-only by default. Deploy only when asked; check the server isn't
  far behind `main` with unrun migrations before pushing.
- Run one-off scripts through stdin with the tenant initialised first.
- 12-factor basics: config in env, dev/prod parity, logs as streams, stateless processes.
