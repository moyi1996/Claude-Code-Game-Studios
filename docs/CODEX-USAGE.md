# Using Claude Code Game Studios With Codex

This repository started as a Claude Code template. Codex can use the same
studio structure, but the integration model is different: Claude Code loads
`.claude/agents`, slash commands, hooks, and rules directly; Codex reads them as
repository guidance through `AGENTS.md` and normal file context.

## Concept Mapping

| Claude Code concept | Codex equivalent |
| --- | --- |
| `.claude/agents/*.md` | Role playbooks Codex can read before specialist work |
| `.claude/skills/*/SKILL.md` | Workflow playbooks Codex can execute manually |
| Slash commands like `/start` | User can name the workflow; Codex reads the matching skill |
| `.claude/rules/*.md` | Path-scoped standards referenced from `AGENTS.md` |
| `.claude/hooks/*.sh` | Optional reference checks; not automatically run by Codex |
| `Task` subagent calls | Codex sub-agent delegation only when the user explicitly requests it |
| `CLAUDE.md` | Historical Claude Code entrypoint; keep for upstream compatibility |
| `AGENTS.md` | Codex entrypoint and project-level instructions |

## Recommended Codex Workflow

1. Start with `AGENTS.md`.
2. If the user names a workflow, read `.claude/skills/<name>/SKILL.md`.
3. If the task belongs to a studio role, read `.claude/agents/<role>.md`.
4. If editing a path with specific standards, read the mapped file in
   `.claude/rules/`.
5. Use `.claude/docs/templates/` for structured documents instead of inventing a
   new format.
6. Verify with the smallest meaningful check before reporting completion.

## Practical Examples

### User says: "Run `/brainstorm` for a cozy farming game"

Codex should read `.claude/skills/brainstorm/SKILL.md`, follow the phases in
that workflow, and use relevant templates from `.claude/docs/templates/`.

### User says: "Use the creative director to review this concept"

Codex should read `.claude/agents/creative-director.md`, then perform the review
using that role's framing, options, trade-offs, and recommendation style.

### User says: "Implement this story"

Codex should read `.claude/skills/dev-story/SKILL.md`, load the story, GDD,
ADR, TR registry, control manifest, and technical preferences, then edit code
according to the applicable `.claude/rules/*.md` files.

## Environment Notes

The original hooks in `.claude/settings.json` invoke `bash`. On Windows, install
Git Bash and ensure `bash.exe` is on PATH if you want to run those hook scripts
manually. `jq` is optional but improves hook validation.

Codex does not need those hooks to read or use the studio workflow.

