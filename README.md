# plan-to-agent-handoff

An agent skill that turns a planning conversation (for example a Claude.ai chat where you worked out what to build) into one paste-ready prompt for a fresh coding-agent session: Claude Code, Codex, Cursor, Gemini CLI, Cline and others.

Most handoff skills summarise a coding session that is already under way. This one is for the step before that: going from a plan in a chat to an agent that starts building.

## What it does

1. **Extract**: goal, scope in/out, stack items tagged `[decided]` or `[proposed]`, rejected approaches with reasons, facts tagged `[confirmed]` or `[unverified]`, precise artifacts (schemas, specs), plan/status, working preferences.
2. **Requirements audit**: skills, MCP servers/plugins, libraries, models and weights, data, accounts and keys, hardware. Each item is marked `available`, `agent-acquires`, or `needs-user`, adapted to the destination agent.
3. **Gap check and questions**: up to two short rounds of multiple-choice questions, only about gaps that change what the agent does first. Remaining gaps become listed assumptions.
4. **Write**:
   - A kickoff prompt with Context, Environment, Scope, Stack, Already decided against, Plan, Constraints, Setup (verify / acquire / ask checklist), Facts to double-check, Open questions, Assumptions, How I want you to work, a STATUS.md instruction, a First task with a stop checkpoint, and a verbatim Appendix for exact artifacts.
   - Optionally, durable `CLAUDE.md` / `AGENTS.md` content so preferences persist across sessions.
   - A short "before you paste" list.

Secrets are never copied into the output; only env var names are used.

## Install

```bash
npx skills add unio207/plan-to-agent-handoff
```

Or copy `plan-to-agent-handoff/` into `~/.claude/skills/` (Claude Code), or zip that folder and upload it in Claude.ai under Settings > Capabilities > Skills.

## Use

At the end of a planning chat, say something like "hand this off to Claude Code", "write me a kickoff prompt", or "I'm ready to build", or run `/plan-to-agent-handoff`.

## License

MIT
