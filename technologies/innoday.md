# InnoDay

> **Internal tooling.** InnoDay is Haviland Software's project and team orchestration
> platform. This page documents how we use it and will not apply outside the
> organisation.

InnoDay holds tickets, boards, projects, releases, and repository links. It is the
authoritative record of what is happening on a project — if something significant
happens, it belongs in InnoDay rather than only in a local file or a chat thread.

## Structure

```
Organisation
└── Project
    ├── Tickets   (TODO / IN_PROGRESS / DONE)
    ├── Boards    (kanban views, scoped to a project or sprint)
    └── Releases
```

Both the CLI and the MCP server resolve the current organisation and project from your
working directory, by walking up to find `.innoday/project.yml`. There is no global
"current org" setting to switch.

## Install

Install InnoDay early in [machine setup](../getting-started/installation-and-setup-guide.md),
straight after uv: every project is set up through it. The minimum version is in the
[radar](../radar/).

1. **Install the CLI.** One package gives you both the `innoday` CLI and its MCP server.

   ```bash
   uv tool install innoday
   innoday --version
   ```

2. **Sign in.** `innoday login` opens your browser. Sign in with the email address you were
   added with. The sign-in is kept in your OS keyring, and it is the only credential: there
   is no team secret or config file to fill in.

   ```bash
   innoday login
   innoday whoami          # who you are signed in as
   ```

   For CI or a script, set `INNODAY_TOKEN` instead of signing in. Never commit a token or
   paste it into a ticket; keep it in the password manager.

3. **Add InnoDay to Claude Code.** The plugin brings the MCP server and the `/innoday:*`
   skills in one step. It needs GitHub access to the `havilandsoftware` organization.

   ```
   /plugin marketplace add havilandsoftware/innoday
   /plugin install innoday@innoday
   ```

   Only want the MCP server? `claude mcp add innoday -- uvx --from innoday mcp-server-innoday`.
   Either way, confirm with `claude mcp list`.

4. **Set up a project workspace**, once [SSH to GitHub](../getting-started/installation-and-setup-guide.md#create-an-ssh-key-and-add-it-to-github)
   works. `innoday init` clones every repo of the project into
   `~/workspaces/<org>/<project>` and writes the `.innoday/project.yml` that every command
   reads.

   ```bash
   innoday projects list           # projects you can reach, each with its init command
   innoday init <org>/<project>
   cd ~/workspaces/<org>/<project>
   innoday status                  # you, the project, its GitHub and board
   ```

   `innoday init` with no argument sets up every project you can reach that is not on this
   machine yet.

**Keep it current** with `innoday upgrade`: it installs the newest CLI and refreshes your
projects. Then run `/mcp reconnect` in Claude Code, because a running MCP server keeps the
old version until it restarts. `innoday refresh`, run inside a workspace, re-pulls its repos
and rebuilds its context.

### When calls fail

- A plain `401` from the CLI means your sign-in: run `innoday login` again.
- An MCP `401` while the CLI works means the server started before you signed in and cached
  the old state: `/mcp reconnect`.
- An old workspace may ask you to run `innoday refresh` once to upgrade it. That is expected.

## Core commands

```bash
innoday tickets list                      # tickets for the current project
innoday tickets list --status IN_PROGRESS  # filter by status
innoday tickets create                    # create a ticket
innoday status                            # am I OK, and is this project OK?
innoday whoami                            # who am I signed in as?
innoday ping api                          # is the API reachable?
```

## Use the CLI, not the API

**Agents, skills, and CI talk to InnoDay through the `innoday` CLI.** Only the web UI
calls the API directly.

Do not reach for `curl`, `httpx`, or a hand-rolled HTTP client against the InnoDay API
in any script or automation. The CLI owns authentication, config resolution, retry
behaviour, and output formatting; bypassing it means reimplementing all four and
breaking whenever the API changes. Use `--format json` when you need machine-readable
output.

## Working conventions

- **Do not pass `--organization` routinely.** The CLI resolves the org from your
  directory. The flag is an override for the unusual case, not something to include by
  default.
- **The current org is never persisted** to shared config — it is derived from the
  working directory every time.
- **Record outcomes in InnoDay, not just locally.** Local caches are convenient;
  InnoDay is the record.

## Related

- [Claude Code](claude.md#mcp-servers) — how MCP servers are registered and why they cache config
- [Release Guide](../getting-started/release-guide.md) — releases are registered in InnoDay
- [dev-check skill](../.claude/skills/dev-check/SKILL.md) — verifies the CLI, sign-in, API and MCP server
