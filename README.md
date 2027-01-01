# Pharloom Runbook

A local Hollow Knight: Silksong guide for a sub-five-hour Act 2 finish. The timed route uses Hunter Crest, rings all five bells, takes Last Judge through Blasted Steps, and recruits Garmond & Zaza for High Halls. A separate checklist covers the Twisted Child ending.

The maintainer finished Run #4 in **3:27:17** and completed Twisted Child on Run #3. See the [run results and route decisions](./HANDOFF.md#current-run).

## Get started with an AI agent

Paste this into a coding agent with terminal access on the computer where you want to use the guide.

```text
Use my GitHub fork of https://github.com/capncrockett/silk-song-speedrun.
If I haven't forked it yet, help me do that. Open my existing checkout or
clone my fork, and make sure origin points to my fork so I can push changes.

Read README.md and AGENTS.md. Check for Node.js 20 or newer, run npm start,
verify the guide loads, and share the local walkthrough and /cursed URLs.

If I only have the bundled Run #2 reference, create and select a blank run
via Run log → New run → Create run. If you can't use my local browser, give
me those steps. If I already have my own run, keep it and all saved records.
```

For help while playing, tell the agent your current room, last checkpoint, or most recent ability. Ask it to use [data/route.json](./data/route.json) to find the next directions, required purchases, and the matching map or pin. For Twisted Child, ask it to use the `cursedGuide` checklist.

Ask your agent about the reasoning behind a step, for example, “Why do we return to Greymoor after Widow?” [Why this route](./HANDOFF.md#why-this-route)

## Start from a terminal

[Fork Pharloom Runbook on GitHub](https://github.com/capncrockett/silk-song-speedrun/fork) so you can commit and push your own changes. With Git and Node.js 20 or newer installed, replace `YOUR-GITHUB-USERNAME` with your account name and run the following.

```sh
git clone https://github.com/YOUR-GITHUB-USERNAME/silk-song-speedrun.git
cd silk-song-speedrun
npm start
```

If you already have a checkout, reuse it to keep its local saves. Check `git remote -v`. If `origin` points to the upstream repository, run `git remote set-url origin https://github.com/YOUR-GITHUB-USERNAME/silk-song-speedrun.git` to point it at your fork. Run `npm start` from the checkout root.

Open [the walkthrough](http://127.0.0.1:4173/) or [the Cursed ending checklist](http://127.0.0.1:4173/cursed). Keep the terminal open while playing and press Ctrl+C there to stop the server. All guide assets ship with the repo. There's no dependency installation or build step.

If port 4173 is busy, try `RUNBOOK_PORT=4174 npm start` on macOS or Linux. In PowerShell, run `$env:RUNBOOK_PORT = '4174'` before `npm start`. Open the URL printed after **Local**. If an agent runs in a remote workspace, start the server in a terminal on your computer to open it in your local browser.

## Use the runbook

- **Start your own run.** Before recording any splits or checking pickups, open **Run log → New run**, name your run, and choose **Create run**. The app selects your new run with blank splits and pickup checks. The bundled Run #2 is a reference with 26 historical splits through Lace 2 at 4:57.
- **Walkthrough.** Step 1 begins in Moss Grotto and guides you through the Marrow toward Silkspear, the first timed split. The browser remembers your reading position for later visits. Use the step numbers in **Sections** to jump ahead, or **Previous** and **Next** to follow the route. Enlarge a map to see it at actual size. Follow the written directions for the selected route and use the pins for exact locations. Original maps can also show skipped branches.
- **Pickups and supplies.** Check items beside steps or in the **Pickups** drawer. Both update the same run. The **Purchase checklist** tracks required rosaries, with optional costs shown separately.
- **Timing.** Enter the cumulative time from the game menu at each split cue, using hours and minutes (`4:57`) or hours, minutes, and seconds (`4:57:32`). The runbook tracks manual splits. Save Grand Mother Silk to finish. The target is strictly below five hours.
- **Twisted Child.** Open **Cursed ending** and choose the runbook entry that corresponds to your Act 2 game file. Use **Run log → New run** to create an entry if needed. Check your actual in-game inventory before starting. The checklist and attempt notes save with that entry.

Splits, pickups, and notes persist in `.runbook/runs.json` once you first save. Git ignores that folder, so pushes to your fork include your tracked changes while your active run data stays local. The runbook tracks your progress independently of the game's save files. Use **Run log → Export run data** for a backup, or copy `.runbook/` when moving to another checkout. To version your results in Git, review the exported JSON and commit it to your fork. The export includes all saved runs and notes.

## Maintain the guide

- [Agent instructions](./AGENTS.md) cover safe startup, route edits, and saves.
- [Current handoff](./HANDOFF.md) records the selected route, research alternatives, and [map screenshots to review](./HANDOFF.md#map-screenshots-to-review).
- [Route data](./data/route.json) drives the walkthrough, map selection, pickup and split prompts, and Cursed checklist. Keep existing IDs when changing labels or directions.
- [Map credits and screenshot instructions](./docs/map-credits.md) cover the bundled originals and replacement screenshots. Restart the server after adding a catalog entry.
- [Code map](./docs/architecture.md) shows where the local server and native browser modules live. [Historical notes](./docs/history.md) preserve earlier route decisions and run results.

Run `npm run check` before handing off changes. It validates the route, saves, assets, and maintained documentation links, then serves the browser modules and Cursed page on an isolated local server. For manual verification that writes data, set `RUNBOOK_DATA_DIR` to a separate directory before launching the app.
