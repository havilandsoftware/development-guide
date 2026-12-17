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
straight after uv. One package gives you both the `innoday` CLI and its MCP server:

```bash
uv tool install innoday
```

For signing in, setting up your projects and connecting Claude Code, follow **Get started**
and **Use it with Claude** on InnoDay's [PyPI page](https://pypi.org/project/innoday/), once SSH to
GitHub works. For the `/innoday:*` skills as well as the MCP server, install the plugin from
inside Claude Code instead: `/plugin marketplace add havilandsoftware/innoday`, then
`/plugin install innoday@innoday`. The minimum version is in the
[radar](../radar/).

## Core commands

```bash
innoday tickets list                      # tickets for the current project
innoday tickets list --status IN_PROGRESS  # filter by status
innoday tickets create "Title"            # create a ticket (title is required)
innoday status                            # am I OK, and is this project OK?
innoday whoami                            # who am I signed in as?
innoday ping api                          # is the API reachable?
innoday blastoff                          # what the release contains; --release tags it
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
