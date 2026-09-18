# Setup check — 2026-09-18

Environment: WSL2 (Ubuntu), project at `~/iphs400/faisalsyed922-cloud.github.io` (Linux filesystem).

| Command | Output | Result |
|---|---|---|
| `claude --version` | `2.1.276 (Claude Code)` | pass |
| `git --version` | `git version 2.43.0` | pass |
| `gh auth status` | `Logged in to github.com account faisalsyed922-cloud` | pass |
| `node --version` | `v24.20.0` | pass |
| `npx --version` | `11.19.0` | pass |
| `uv --version` | `uv 0.12.8 (x86_64-unknown-linux-gnu)` | pass |
| `python3 --version` | `Python 3.12.3` | pass |

Not part of the seven, but needed later:

| Command | Output | Needed for |
|---|---|---|
| `jq --version` | `command not found` | the Part 3.6 command-log hook |
| `rtk --version` | `command not found` | Exercise 3.1 |
