# Port learnings — keybind (Game Key Hub)

Date: 2026-12-22
Ported by: Claude Code on the web
Tier: static, then storage in SQLite the same day

## What I assumed that was wrong

- **"No database, so there is no data to migrate."** The data is in
  localStorage, which is tied to the *address*. At `keybind.hopsakee.top` the
  app starts empty, and its own export/import is the only way across.
- **"The app has export and import, so the move is covered."** The import was
  lossy. Rehearsed with the old build: it turned `Baldur's Gate` into
  `Baldur&#x27;s Gate`, refused the whole file when one note was over 1000
  characters (the notes field has no limit), and brought back default actions
  that had been deleted. Fixed in the new build, which is the side that imports;
  the export from Lovable was already complete.
- **The Lovable `package-lock.json` can look fine and still hang.** 16 of 779
  entries resolved to Lovable's private mirror (`europe-west1-npm.pkg.dev`).
  `npm ci` did not fail, it retried for ten minutes. Replacing the host with
  `registry.npmjs.org` fixed it, and the integrity hashes still matched, so no
  re-resolve was needed.

## Where the iterations went

1. The hanging `npm ci` above.
2. Docker Hub answered 429 to every pull from the sandbox. Tested without
   containers instead: the build on Node 24 from nodejs.org, and the Caddy 2.11
   release binary running both the app's Caddyfile and the real site block.
   **So the image itself was not built before the first deploy.**

## Gotchas discovered

- `grep -c pkg.dev package-lock.json` before the first `npm ci`.
- Rehearse the import with awkward data: apostrophes, `<`, `/`, a very long
  note, a `data:` image, a deleted default. Compare the resulting state with
  the file, key by key.
- An app where users paste image URLs needs `img-src https:` in its site CSP.
- `/game/<id>` got no `Cache-Control` with the listed-paths matcher the earlier
  apps use. `not path /assets/* /workbox-*.js` covers deep links as well.
- The vestigial Supabase client was not in the bundle at all, because nothing
  imported it. Removing it changed nothing at runtime.

## What should become a template

- keybind's `Caddyfile`, with the `not path` matcher, over the earlier ones.

## Proposed playbook edits

Applied: "Static apps with data in the browser", and the lockfile line.

## Open questions for Jelle

None.

## What only showed up on the real server

- **"All apps are down" was the firewall, not the deploy.** Every container was up.
  A timeout, rather than an error page, on every site at once means the traffic
  does not arrive: check the firewall before the containers.
- **A new site needs its first certificate, the old sites already have one.** With
  ports 80 and 443 not open to everyone, Let's Encrypt cannot reach the server:
  the old sites work and only the new one fails. The old ones would follow later,
  because they cannot renew.
- **The backup script could not create its folder.** The deploy had made the parent
  with sudo, so it belonged to root. The rehearsal ran in a folder the tester
  owned, and could not show this.
- The images built and started on the first deploy, although they had never been
  built before.
