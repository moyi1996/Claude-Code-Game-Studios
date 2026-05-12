# Codex Project Instructions

This repository is a Codex-friendly adaptation layer for Claude Code Game
Studios. The original `.claude/` files remain the source material for studio
roles, workflows, hooks, path rules, and templates. Codex should use them as
project guidance, not as automatically registered Claude Code commands.

## Core Rule

When generating content under an `openspec/` directory, prefer Chinese
descriptions.

## How Codex Should Use This Repository

- Treat `.claude/agents/*.md` as role playbooks. Before doing specialist work,
  read the matching agent file when it is relevant, then apply the role's
  responsibilities and quality bar in normal Codex workflow.
- Treat `.claude/skills/*/SKILL.md` as workflow playbooks. If the user names a
  slash command such as `/brainstorm`, `/dev-story`, or `/gate-check`, read that
  skill file and execute the underlying workflow manually in Codex.
- Treat `.claude/rules/*.md` as path-scoped standards. Before editing game code,
  docs, data, tests, or prototypes, read the applicable rule file and follow it.
- Treat `.claude/docs/templates/` as the preferred template library for new game
  design, architecture, production, testing, UX, release, and review documents.
- Treat `.claude/docs/technical-preferences.md` as the project configuration
  source of truth once `/setup-engine` or an equivalent Codex setup has filled it
  in.

## Codex Agent Delegation

Codex sub-agents are not the same as Claude Code subagents. Only delegate to
Codex sub-agents when the user explicitly asks for sub-agents, delegation, or
parallel agent work. When delegation is requested, map the desired Claude role to
Codex tasks by reading the corresponding `.claude/agents/*.md` file first.

## Workflow Expectations

- Keep the user in control of strategic game decisions: present options,
  trade-offs, and a recommendation when a choice affects scope, vision,
  architecture, schedule, or release quality.
- For direct implementation requests, make the requested change using the
  repository's established patterns, then verify it when practical.
- For document-generation workflows, prefer drafting from the relevant
  `.claude/docs/templates/` template and preserve traceability between GDDs,
  ADRs, epics, stories, and tests.
- For code work, route by domain:
  - `src/gameplay/` -> `.claude/rules/gameplay-code.md`
  - `src/ai/` -> `.claude/rules/ai-code.md`
  - `src/networking/` -> `.claude/rules/network-code.md`
  - `src/ui/` -> `.claude/rules/ui-code.md`
  - `src/core/` or engine/framework code -> `.claude/rules/engine-code.md`
  - `src/tools/` -> `.claude/rules/engine-code.md` unless a more specific rule applies
  - `assets/shaders/` -> `.claude/rules/shader-code.md`
  - `assets/data/` -> `.claude/rules/data-files.md`
  - `prototypes/` -> `.claude/rules/prototype-code.md`
  - `tests/` -> `.claude/rules/test-standards.md`
  - `design/` -> `.claude/rules/design-docs.md`

## Verification

- Prefer lightweight checks first: format validation, JSON/YAML parsing, targeted
  tests, and static review of the edited files.
- The original `.claude/hooks/*.sh` are Claude Code hooks. They may be used as
  reference checks, but they require Bash on PATH and are not automatically run
  by Codex.
- Do not push, force-push, reset hard, or clean the working tree unless the user
  explicitly asks.

