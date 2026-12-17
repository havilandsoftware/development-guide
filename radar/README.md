# Technology Radar

The versions, install links and install commands `/dev-check` uses. **This folder is the source of
truth for version floors** — nowhere else in the guide repeats them.

- One file per snapshot, named `YYYY-MM-DD.csv` (a second one the same day adds a letter: `YYYY-MM-DDb.csv`). `LATEST` names the current one, and must always
  be the name that sorts last (CI checks). `install.sh` and `/dev-check` use it unless you pass
  another.
- Rows sorted by `technology`, case-insensitive. Fields are split on commas, so **no field may
  contain a comma**, and nothing is quoted.
- To move a floor or change a command, add a new dated file and update `LATEST`. Never edit an old
  one, so earlier radars stay usable.

| Column | Meaning |
|--------|---------|
| `technology` | Must match a tool name in the [dev-check skill](../.claude/skills/dev-check/SKILL.md) check table |
| `version` | A floor written with a `+` (`2.55+`), or `any`. Never an exact pin |
| `url` | The official install page |
| `tier` | `core`, `platform`, `project` or `devops` — decides ❌ vs ⚠️ vs N/A in `/dev-check` |
| `requires` | Tools that must be installed first, `;`-separated. `/dev-check` installs in this order. `uv` also stands for "`~/.local/bin` is on PATH", which uv's installer sets up |
| `linux` | Install-or-upgrade command for Ubuntu/WSL. Empty = too involved to script; follow `url`. `-` = not used on this OS |
| `macos` | The same for macOS. `brew` commands implicitly require Homebrew |

`/dev-check` runs these commands exactly as written. It never makes one up, and it hands back any
command containing `sudo` for you to run. Files before `2026-09-29.csv` have only the first three
columns, and `2026-09-29.csv` has no `tier`.

**CI runs every `linux` command on a bare Ubuntu** in `requires` order, then checks each floor
(`.github/scripts/radar-linux.py`). A command that doesn't work there doesn't merge. A command
that runs a script from [`sh/`](../sh) on `main` runs the checkout's copy in CI; that script is the
only copy of those steps.

Use a specific radar with:

```bash
curl -fsSL https://raw.githubusercontent.com/havilandsoftware/development-guide/main/install.sh | sh -s -- 2026-09-28.csv
```

The floors in the newest file were last verified 2026-12-17. TypeScript and pnpm stay on their
current major (6 and 11): their next majors change project files, so moving them is a project decision.
