# skills

Agent skills that work across coding agents: **Claude Code**, **Codex** and **Gemini CLI**.
Each skill is a folder with a `SKILL.md` that follows the open
[Agent Skills](https://agentskills.io) format, plus optional reference files.

## Skills

| Skill | What it does |
|---|---|
| [`repo-mapper`](repo-mapper/SKILL.md) | Maps a backend, frontend or fullstack repo into a verified knowledge base for agents: an `AGENTS.md` router plus `overview/`, `architecture/`, `flows/`, `data/`, `gotchas/` and `operations/`. Every statement has a `file:line` citation and is checked by an adversarial verifier before it is written. Works with or without subagents. |

## Install

### Any agent, with the `skills` CLI

```sh
npx skills add matteovalerio/skills --skill repo-mapper        # into the current project
npx skills add matteovalerio/skills --skill repo-mapper -g     # for your user, all projects
```

Add `-a claude-code`, `-a codex` or `-a gemini-cli` to target one agent only.

### Manually

Clone once and link the skill where your agent looks for it, so `git pull` updates it:

```sh
git clone https://github.com/matteovalerio/skills.git ~/src/skills

# Claude Code
ln -s ~/src/skills/repo-mapper ~/.claude/skills/repo-mapper
# Codex
ln -s ~/src/skills/repo-mapper ~/.codex/skills/repo-mapper
# Gemini CLI (also reads ~/.agents/skills)
ln -s ~/src/skills/repo-mapper ~/.gemini/skills/repo-mapper
```

Create the target folder first if it does not exist, then restart the agent.
Check that it is loaded by asking the agent which skills it has (Gemini CLI: `/skills list`).

## Use

Ask in plain language: the agent picks the skill from its description.

```
Map this repo into a knowledge base for agents.
Refresh the knowledge base in ~/docs/my-api after the last commits.
```

`repo-mapper` starts by asking a few setup questions: which agent you use, where to put the
knowledge base, which environments are safe to query. It never writes to the mapped repo,
except for a small pointer file that is kept out of git. It never runs anything against
shared environments: it prepares read-only queries for you to run.

## Provider support

| | Claude Code | Codex | Gemini CLI |
|---|---|---|---|
| Subagents with a model per agent (mode A) | ✓ | ✓ | ✓ |
| Manual sessions via task files (mode C) | ✓ | ✓ | ✓ |
| Tested end to end | ✓ (mode A) | not yet | not yet |

Model tiers and per-tool details: [`repo-mapper/references/providers.md`](repo-mapper/references/providers.md).

## Contributing

One folder per skill, with a `SKILL.md` whose frontmatter has `name` and `description`. Keep
skills provider-agnostic: name model tiers and capabilities, not specific models or tools,
and put tool-specific details in a `references/` file.
