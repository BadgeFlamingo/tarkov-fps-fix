# Contributing to Tarkov FPS Fix

Thanks for helping make Tarkov FPS Fix, the free FPS boost and stutter fix for Escape from Tarkov, better. Bug reports, setting suggestions with a source, benchmark results, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/BadgeFlamingo/tarkov-fps-fix/issues) and [Discussions](https://github.com/BadgeFlamingo/tarkov-fps-fix/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Tarkov FPS Fix will not become
These are not up for discussion, so please do not spend time on them:
- No code injection, no reading or writing of game memory, no DirectX hooks, no in-game overlay.
- No changes to the game process, its priority or its affinity, and no files inside the game install folder.
- No screen filters, LUT or color-profile tools (Battlestate Games has banned players for these).
- No background "RAM cleaner" service, registry tweak packs or driver hacks.
- No account, no telemetry, no ads.
- No claim that Tarkov FPS Fix is "undetected", "ban-proof" or approved by Battlestate Games.

## Reporting a bug
Use the **Bug report** template. The most useful things to include: the Tarkov FPS Fix version, operating system, your GPU, CPU and RAM, the map, what you saw and what you expected. *Settings → Copy diagnostics* fills most of it and contains no account names.

## Development setup
```bash
git clone https://github.com/BadgeFlamingo/tarkov-fps-fix
cd tarkov-fps-fix
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **New or changed setting**: say which file and key it writes, the old and new value, why it helps and a source (patch notes, a benchmark you ran with the CSV attached).
- **Every change is reversible**: it goes through the backup system and is listed in the Backups diff.
- **Estimates**: changes to the per-map fps model need before/after benchmark CSVs from at least two PCs.
- **UI** changes follow `design/DESIGN.md`: Barlow and Barlow Condensed, one flat orange accent `#ff7d33`, 4 px radii, 1 px hairlines, no gradients, no emoji in the UI. Re-render the screenshots with `python design/render.py .`
- No new network requests without discussion. The only automatic request is the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Game data
Setting names and file keys change with game patches. When you fix one, write the game version you tested in the PR.

## Code of conduct
Be kind, assume good intent, keep discussions about the work. No cheat requests, no links to cheats, no harassment of other players or of the game's developers.

By contributing you agree that your contribution is licensed under the MIT License.
