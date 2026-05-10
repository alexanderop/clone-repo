# clone-repo

A Claude Code skill that vendors a third-party repo into your current project as a `git subtree --squash` under `repos/<name>/`, then wires it into `AGENTS.md` so coding agents read real source instead of fighting stale training data.

Inspired by Michael Arnaldi's *"Vibe Engineering Effect Apps: Just Clone the Repo"* — agents are post-trained on reading code, not prose, so feed them code.

## Usage

```
$clone-repo https://github.com/Effect-TS/effect
$clone-repo https://github.com/tc39/proposal-pipeline-operator pipeline main
clone https://github.com/sindresorhus/ky as a subtree for the agent
```

The skill will:

1. Verify the working tree is a clean git repo with at least one commit.
2. Resolve the remote's default branch if not given.
3. Run `git subtree add --prefix=repos/<name> <url> <branch> --squash`.
4. Append a "Reference repositories" section to `AGENTS.md` (or `CLAUDE.md`) pointing at the new subtree.
5. Print the exact follow-up prompt for distilling `patterns/<topic>.md` and the manual upgrade command.

## What it deliberately does NOT do

- **No `patterns/*.md` generation.** That's a per-topic step you invoke explicitly so the model self-selects which subset of the library you care about. Megadoc patterns from a whole library defeat the point.
- **No ESLint / TypeScript strictness setup.** Orthogonal, project-wide.
- **No auto-pull.** Re-running on the same name will refuse — see Updating below.

## Installation

```bash
npx skills add https://github.com/alexanderop/clone-repo --skill clone-repo
```

Or copy `skills/clone-repo/` into your project's `.claude/skills/` folder.

## Updating a vendored repo

```bash
git subtree pull --prefix=repos/<library> <url> <branch> --squash
```

## Why this exists

> Most of my time as a programmer is now spent setting up repositories so that coding agents can act well inside them.
>
> — Michael Arnaldi

Coding agents are post-trained primarily on reading and producing code in a project. They are *less* trained on prose docs and on calling unfamiliar MCP tools. Cloning a library's source into your tree feeds the model the input it's best at consuming, while bypassing stale training data.

The skill stops at vendoring + wiring. Pattern distillation is a separate, on-demand step.

## Structure

```
skills/clone-repo/
  SKILL.md     # the prompt the agent follows: preflight, subtree add, AGENTS.md wiring
```

That's it. No assets, no scripts, no references. The skill body is the whole thing.
