# Claude Code

Claude Code is an AI-powered CLI tool that assists with software development tasks. It provides intelligent code generation, refactoring, and project management capabilities.

## Installation

Install Claude Code with Anthropic's native installer:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

For complete installation instructions, see the [Claude Code documentation](https://docs.claude.com/en/docs/claude-code).

### Project Configuration

Claude Code reads a `CLAUDE.md` file at the repository root and loads it into every session.
Use it to encode the standards in this guide so they apply automatically rather than relying on
each developer to remember them:

- Git workflow rules (feature branches, PR-only merges — see [git.md](git.md))
- Coding standards and linting expectations (see [standards.md](standards.md))
- Build, test, and release commands for the project

Keep it short and current. [Writing CLAUDE.md and AGENTS.md](agent-instructions.md) lists the top
10 anti-patterns, and `/dev-check` reviews a project's files against them.

Project-specific skills belong in the repository's own `.claude/skills/` directory, versioned
alongside the code they automate.

### Skill Scope

When deciding where a skill belongs, the test is how widely it applies:

**Broadly applicable — worth sharing across projects:**
- Developer tooling (environment setup, onboarding, repo auditing)
- Git and release workflow automation
- Anything a developer on any project would use

**Project-specific — keep it in that project's `.claude/skills/`:**
- Anything tied to a single client or product, or that references product-specific services
- Workflows unique to one team
- Anything that embeds client data, credentials, or service endpoints

Never commit client data, credentials, or service endpoints into a skill regardless of where it
lives.

### Skills in This Guide

This repository ships two skills, and they work from any clone of it — nothing else to install:

- [`/dev-check`](../.claude/skills/dev-check/SKILL.md) — audits your machine against the
  [Installation and Setup Guide](../getting-started/installation-and-setup-guide.md). It also holds
  the version floors the guide quotes, so it is the place to update a version.
- [`/interview`](../.claude/skills/interview/SKILL.md) — guided walkthrough of the
  [interview task](../getting-started/interview-test.md).

Both live in `.claude/skills/`, so cloning this repository and running `claude` from inside it makes
them available immediately:

```bash
cd ~/workspaces/development-guide && claude
> /dev-check
```

They are written as instructions rather than scripts, so you can also follow them by hand. To use
them from anywhere, copy the directories into `~/.claude/skills/`.

## MCP Servers

The [Model Context Protocol](https://modelcontextprotocol.io/) lets Claude Code talk to
external tools and services directly, rather than through shell commands you write by hand.

```bash
claude mcp list              # what's registered
claude mcp add <name> -- <command>
```

Servers are configured per user and available in every session. Two notes that come up
repeatedly:

- **A server caches its configuration at startup.** If you change credentials or config
  after the server is running, calls keep failing with the old values until you reconnect
  (`/mcp reconnect`). A uniform `401` across every call on a server that used to work is
  almost always this, not a network fault.
- **Never put credentials in the MCP command line** — they end up in shell history and in
  `claude mcp list` output. Have the server read them from its own config file.

Internal tooling: see [InnoDay](innoday.md) for that server's setup. Its plugin brings the MCP
server and skills in one step; an MCP `401` while the CLI works is the cached-config case above.

## Best Practices

### Always Use Plan Mode
Plan mode is critical for complex tasks. It allows Claude to:
- Break down work into clear steps
- Get your approval before implementing
- Ensure alignment with your goals before writing code

Start plan mode by using the `/plan` command or specifying your intent upfront.

### Plan Format
Every plan or design Claude writes uses the same sections, in the same order. A reader should know
what changes, how it behaves, and when it is finished without reading any code.

**Style**
- **Short.** One idea per line; bullets, numbered steps and small tables over paragraphs.
- **Step by step.** Behaviour is written as numbered flows, in the order things happen.
- **Outcome first.** Code detail (files, functions) stays inside *Build*.
- **Honest.** Anything undecided or unverified goes in *Open / unsure*, with a recommended pick.

```markdown
# <Feature>: <A> ⇄ <B>

## 1. Goal          — 3–5 bullets, outcomes only
## 2. Terms         — only new or ambiguous words
## 3. Rules         — numbered, one line each; what must always hold
## 4. Flows         — **A. <Scenario>** then numbered steps; one flow per scenario
## 5. Done when     — [ ] checkable outcomes a reviewer verifies
## 6. Build         — one PR per repo, short enough to review: what it delivers; Reuse / New / DB change
## 7. Open / unsure — decision or unknown, plus the recommended pick
## 8. Verify        — tests per flow, then a live check per flow
```

### Creating GitHub Issues with Claude
Use the GitHub CLI integration to create well-structured issues efficiently:

```bash
gh issue create --title "Issue Title" --body "Description"
```

**Key principles when creating issues:**
- **Re-plan to force code reuse**: Before implementing, have Claude analyze existing patterns and architectures to maximize code reuse
- **As few issues as the work needs**: Start from one. Split only when it would be too big to review, or when parts ship at different times
- **Be pragmatic about modifications**: Focus on targeted changes rather than large rewrites. Modify only what's necessary to achieve the goal

### Setting Up a Design Agent
A design agent helps ensure architectural consistency and proper planning before implementation.

**Configuration steps:**
1. Create a `.claude/` directory in your repository
2. Define agent prompts for architectural review
3. Configure the agent to validate changes against established patterns
4. Use the agent to review proposals before implementation

For detailed agent configuration, see the [Claude Code Agents documentation](https://docs.claude.com/en/docs/claude-code/agents).

## Additional Resources
- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [GitHub CLI Documentation](https://cli.github.com/manual/)
- [Effective Prompting Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)

## Parallel Development

Running multiple Claude Code sessions simultaneously across isolated git worktrees is the single biggest productivity unlock, per the Claude Code team.

### How It Works

Each worktree is a full checkout of the repo on its own branch, with its own Claude session. Sessions work independently without interfering with each other.

Worktrees live in a `.worktrees/` directory, never as sibling folders next to the repo. A sibling named `<repo>-<branch>` looks like a separate project, and a workspace full of them makes it impossible to tell which directories are the real repos. Use `<repo>/.worktrees/<branch>` (gitignored) for a single repo. Where several repos sit side by side in one workspace, a shared `<workspace>/.worktrees/<repo>-<branch>` works too. If a tool creates the worktree for you (Claude Code's `--worktree`, or a skill), leave it where the tool puts it.

```bash
# Create a worktree for each parallel task (add .worktrees/ to .gitignore once)
git worktree add .worktrees/add-auth -b parallel/add-auth
git worktree add .worktrees/fix-payments -b parallel/fix-payments

# Launch a Claude session in each (run in separate terminals)
cd .worktrees/add-auth && claude
cd .worktrees/fix-payments && claude

# Clean up when done — this removes the checkout, not the branch
git worktree remove .worktrees/add-auth
```

**Core rule**: Only one agent should edit a given file at a time. Design task boundaries so file changes don't overlap between sessions.

### Multi-Repo Sessions

Give Claude access to additional repositories in a session. `<other-repo>` below stands for any repo you want Claude to read alongside the current one:

```bash
# At launch
claude --add-dir ~/workspaces/<other-repo>

# Inside a running session
/add-dir ~/workspaces/<other-repo>
```

To always load a repo, add it to `.claude/settings.json` under `permissions` (not at the top level). It takes effect only once you trust the folder:

```json
{
  "permissions": {
    "additionalDirectories": ["/home/<you>/workspaces/<other-repo>"]
  }
}
```

### Self-Improvement Loop

After every correction or mistake Claude makes, update the project's `CLAUDE.md` with a rule to prevent repeating it:

> "Now update CLAUDE.md so you don't make that mistake again."

### Reference

These patterns are drawn from Boris Charny's (Claude Code team) published configuration:
- [bcherny-claude CLAUDE.md](https://github.com/0xquinto/bcherny-claude/blob/main/CLAUDE.md) — full configuration with parallel dev, session management, automation, and self-improvement patterns
