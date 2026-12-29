# Port learnings — lan-party-planner (Lan Party Planner)

Date: 2026-12-28
Ported by: Claude Code on the web
Tier: rewrite to Python (FastHTML and SQLite), behind Authelia. **Live since 2026-12-29.** The import was
rehearsed with the real export in a sandbox.

## What I assumed that was wrong

- **"The migrations rebuild the live schema."** They do not: a policy uses `profiles.approved`, and no
  migration creates that column. Replaying them stops there. The import therefore reads the exported data
  and not the migrations.
- **"The old app is the specification."** Reading it for the rewrite turned up bugs that a straight port would
  have carried over. "Won't play" ended in an error after the old preferences had been deleted. The profile
  policy let every user approve themselves. The optimizer could put one player in two groups.
- **"The picture lookup only needs its edge function replaced."** The service it calls (RAWG) now wants an API
  key on every request, and the function sends none. It was dropped.
- **"The export will be a `.backup`."** It came as one CSV per table, so the import was written twice. Ask for the
  export before writing the import.

## Where the iterations went

1. The preference sliders. Dividing points gives fractions. Rounding only when saving broke as soon as a game
   with a fraction was locked. Now everything is rounded when a change is finished, not during a drag.
2. Testing through the sandbox's proxy: `curl` needs `--noproxy '*'` for localhost, and Chromium must start
   without the proxy variables.

3. The address and the name of the app changed after everything was ready. Now a question at the start.
4. The security review and the simplify pass came after the merge, so their fixes needed a second round of pull
   requests. Now a step before the merge.

## Gotchas discovered

- A forged `Remote-User` or `Remote-Groups` header must be refused. Test that through the real Caddyfile, with a
  small server that stands in for Authelia.
- Whether the server allows a change must not depend on what the page shows: the group check is in one place,
  before all routes under `/admin`.
- The 30 unit tests did not find the slider bug. The browser test did.

## What should become a template

- `import_lovable.py`, and the layout of the app: `app.py`, `ui.py`, `store.py`, one small `static/app.js`.

## Proposed playbook edits

Applied: "Rewriting an app to FastHTML and SQLite", "Checks for every app", and in `prompts/START-A-PORT.md` the
questions to ask first and the reviews before the merge.

## Open questions

None. No problems were reported from the first deploy on the real server. Not confirmed: the import and the first
backup there.
