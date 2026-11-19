# Security policy

## Supported versions
Only the latest release of Tarkov FPS Fix receives security fixes. The app checks GitHub Releases for updates once a day (you can turn this off in Settings).

## Reporting a vulnerability
Please **do not** open a public issue. Report privately through
[GitHub Security Advisories](https://github.com/BadgeFlamingo/tarkov-fps-fix/security/advisories/new).
Include the version, operating system and steps to reproduce.
We aim to reply within 72 hours and to ship a fix for confirmed issues within 14 days.

## Scope
- Anything that makes the app write outside the game's settings folder, its own data folder or the two Windows options it lists.
- Crafted settings files that crash the reader or make it write somewhere else.
- Anything that lets another program or a web page change the backups or trigger Apply all.
- The updater: anything that could install an unsigned or tampered build.

## What Tarkov FPS Fix does not do
It has no account system, sends no telemetry and uploads nothing. It does not read or write game memory, inject code, hook DirectX or change the game process. The only automatic network request is the update check.
