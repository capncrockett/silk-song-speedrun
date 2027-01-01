# Working on Pharloom Runbook

## Launch for a player

- For a new runner, use their GitHub fork so they can commit and push their own changes. Reuse their existing checkout if available and use the README's setup steps to point it at their fork.
- Work from the repository root with Node.js 20 or newer and start the local server with `npm start`. The console prints the actual loopback URL. Setup has no dependency install or build step.
- Verify the guide loads at that URL. Open it if you have a browser on the same machine, then share the actual URL and the `/cursed` link. If your session can't keep the server running or hosts it on another computer, point the player to the [local terminal steps](./README.md#start-from-a-terminal).
- On a fresh checkout, Run #2 is the bundled reference. When setting up a player's first run, create and select a blank record via **Run log → New run → Create run** before they record splits or check pickups. If you can't use the player's local browser, give them those steps. Reuse an existing personal run and preserve all saved records.
- For help during play, use the relevant entry in [data/route.json](./data/route.json) for the selected directions, checklist, and pins. Match its map IDs in [assets/maps/catalog.json](./assets/maps/catalog.json). Use `cursedGuide` for Twisted Child.
- For questions about why the route makes a choice, start with [Why this route](./HANDOFF.md#why-this-route) and follow the linked decision notes. Identify when a reason comes from a player report or scout result.

## Maintain the repository

- Read [HANDOFF.md](./HANDOFF.md) for current route decisions, completed runs, and unresolved scout or screenshot questions. The README is the public setup guide.
- Keep the app local and dependency-free. Maintain one timed route and keep research alternatives in the handoff.
- Edit `data/route.json` for route copy and map pins. Keep checkpoint and preparation IDs stable so recorded runs still match.
- Treat `.runbook/runs.json` as the active save after it exists. Use `data/seed-runs.json` for the starting import. Preserve reported times and separate scout from timed results.
- Keep browser source in `public/`, original images and their catalog in `assets/`, and map credits and historical notes in `docs/`. Update the current handoff for new decisions; treat `docs/history.md` as archival.
- For code changes, use [docs/architecture.md](./docs/architecture.md) to find the owning module. Keep `public/app.mjs` focused on startup and cross-feature callbacks; put behavior in the relevant `public/ui/` module and pure domain rules in `public/model.mjs`.
- Preserve one shared browser state and the existing revision-safe save path. Use explicit callbacks for cross-feature updates, and keep the code map current when ownership changes.
- Verify affected browser interactions after UI changes. Use an isolated `RUNBOOK_DATA_DIR` for tests that write; never test against the active save.
- Run `npm run check` after changes.
