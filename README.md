# agent-data skills

Skills for discovering website APIs, requesting new capabilities, and building recurring data workflows with agent-data.

| Skill | Purpose |
|---|---|
| `agent-data-search` | Find existing APIs and inspect their current contracts. |
| `agent-data-build` | Turn a desired workflow into a request for a new API. |
| `agent-data-extend` | Request additional capabilities for an existing API. |
| `agent-data-monitor` | Combine retrieval, state, scheduling, and delivery into recurring workflows. |
| `agent-data-cli` | Install, authenticate, call APIs, notify, and recover from CLI errors. |

## Install

Requires Node.js 22.20.0 or later. Install through [Vercel's skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add agent-data/skills --global --agent codex
```

Select all five skills; they link to one another. Use `--agent claude-code`, `--agent openclaw`, or `--agent hermes-agent` for other hosts. Multiple names can follow `--agent`. Omit `--global` to install into the current project. For a NanoClaw project, run the project-scope installation from its repository with `--agent claude-code`.

For sign-in and CLI installation too, CLI 0.13.0 and later offer setup. For Codex at a terminal, run the following command.

```sh
npx --yes agent-data@latest init --codex
```

Earlier CLI releases install the legacy single skill. Use the direct Vercel command above for this five-skill set. After installation or an update, restart the agent and check all five skills in its active profile.

## Refresh

For a CLI release that selects a tested skills commit, setup and retries use that revision for all five skills. A correction becomes the setup default when a new CLI release selects it. Upgrading the CLI alone leaves installed files in place. A generic Vercel update can stay on the previous revision.

If `agent-data --help` lists `skills`, check `agent-data skills update --help`. On releases that support it, preview with `agent-data skills update --codex --dry-run` for Codex or substitute your target. Review edits and shared destinations. Remove `--dry-run` only after approval.

For independent installations that track this repository's default branch, refresh global skills through Vercel.

```sh
npx skills update agent-data-cli agent-data-search agent-data-build agent-data-extend agent-data-monitor --global
```

CLI 0.16.0 installs from the default branch. In Vercel skills 1.7.4, `check` is an alias for `update` and can change installed files.

For an independent project installation, repeat the original explicit-target install from that project. In the NanoClaw checkout, after approving replacement, run the following command.

```sh
npx skills add agent-data/skills --agent claude-code --skill agent-data-cli agent-data-search agent-data-build agent-data-extend agent-data-monitor --yes
```

For a legacy standalone `agent-data` skill, inspect the installed copy before removing it and installing all five.

```sh
npx skills list --global
npx skills remove agent-data --global --agent codex
npx skills add agent-data/skills --global --agent codex
```

Use the agent and scope where the old copy is installed. Copied legacy files do not automatically gain update tracking. If Vercel does not recognize an old installation path, remove that specific copy through its original installation method.

## Compatibility

These skills use the Agent Skills format. Codex, Claude Code, OpenClaw, and Hermes installation paths are delegated to Vercel; NanoClaw uses its project's Claude Code skill layout. Installation and asset resolution are distinct from validation inside an agent's runtime. Consult current CLI help and the selected API's docs before executing commands.

Supporting files are inside each skill directory. Keep all five skill directories together so sibling links resolve.
