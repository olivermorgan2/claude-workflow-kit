# CLAUDE.md — Kit Repository Rules

This file is the project rules for Claude Code when working **inside the
Claude Code Workflow Kit repository itself**. It is not the `CLAUDE.md`
that gets generated for a target project — that one is rendered from
`templates/claude-md-template.md`.

## Project context

- This repo is the **source** of the workflow kit. It ships skills,
  templates, docs, and examples.
- Users install the kit into a **target project** under `.claude/skills/`.
  See [`docs/repo-structure.md`](docs/repo-structure.md).
- The kit is scoped to **new projects only**. Do not add migration
  tooling for existing repos.
- The workflow is **GitHub-first** and **plan-first, issue-by-issue**
  for execution.
- The branching and PR model follows [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow).

## Guiding documents

- [`docs/repo-structure.md`](docs/repo-structure.md) — kit vs. target-project layout
- [`docs/workflow-guide.md`](docs/workflow-guide.md) — action-oriented walkthrough of the kit
- [`docs/skills.md`](docs/skills.md) — functional skill reference
- [`docs/architecture.md`](docs/architecture.md) — how the kit itself is organized
- [`README.md`](README.md) — positioning and product direction

## Working rules

- Follow the plan-first execution model: propose a plan, wait for
  approval, then implement.
- Keep work scoped to the GitHub issue being worked on.
- Reference issue numbers in commit messages when the change is driven by
  them.
- Keep the kit lightweight — no premature automation, no speculative
  abstractions.
