---
name: plan-to-agent-handoff
description: "Turn the current planning conversation into one complete, paste-ready prompt that starts a fresh coding-agent session (Claude Code, Codex, Cursor, Gemini CLI, Cline and others) with nothing left to guess. Extracts goal, scope, decisions (user-decided vs assistant-proposed), rejected approaches and preferences; audits every skill, MCP server, library, model, key and hardware need; asks short multiple-choice questions to fill gaps; then writes the prompt plus optional CLAUDE.md/AGENTS.md content. Use when the user says things like: hand this off to Claude Code, write a prompt to start building this, move this to my coding agent, I'm ready to build, give me a kickoff prompt, prompt for a new session, continue this in Codex/Cursor, package this plan for an agent, handoff, or /plan-to-agent-handoff. Also use when a planning chat ends with a decided plan and the user wants an agent to implement it."
---

# Plan-to-agent handoff

Produce one prompt the user pastes as the first message in a fresh coding-agent session. That session has none of this conversation. The prompt must stand alone: the agent's first move must be correct without guessing, it must know how to obtain everything it needs, and it must know when to stop and check in.

The input is usually a planning chat (for example in Claude.ai), not a repo. Work only from what the conversation, the user's saved preferences/memory, and the user's answers actually contain.

## Phase 1: Extract

Identify the project. If the conversation covers several, ask which one first.

Pull out:
- **Goal** and why the user wants it.
- **User context** that changes implementation: background and skill level, OS, hardware/compute, machines involved, time or budget limits.
- **Scope**: what is in, what is explicitly out (non-goals).
- **Destination agent**: which coding agent will receive the prompt (Claude Code, Codex, Cursor, Gemini CLI, Cline, other) if stated.
- **Stack and architecture**: tag every item `[decided]` (the user chose or confirmed it) or `[proposed]` (the assistant suggested it and the user never confirmed). Never present a proposal as a decision.
- **Rejected approaches**: options discussed and dropped, each with the reason. The new agent will otherwise re-propose them.
- **Facts and their status**: tag claims `[confirmed]` (stated by the user or checked in the chat) or `[unverified]` (assumed, remembered, or mentioned in passing, e.g. "I think the API supports batching").
- **Precise artifacts**: schemas, specs, API contracts, data formats, file trees, config, code snippets, naming decisions, or wording that must be reproduced exactly. List each one; Phase 5 decides how it travels.
- **Plan/phases and current status**: what already exists, what has been done, what is next.
- **Open questions** and undecided options.
- **Working preferences** for coding agents: autonomy, when to ask, testing, commits, communication style.
- **Secrets**: note any API keys, tokens, passwords, connection strings, or private URLs that appear anywhere in the conversation. Record only the env var name to use for each; never carry the value forward.

## Phase 2: Requirements audit

List everything the agent needs for the first task and the near-term phases. For each item record what it is, why it is needed, and how it is obtained.

- **Skills**: agent skills referenced in the conversation or that clearly fit the work (reverse engineering, design, testing, deploy). Note whether each is known to exist, must be created by the user, or is uncertain.
- **MCP servers / plugins / connectors**: GitHub, Figma, browser, database, etc.
- **Libraries and toolchains**: runtimes and versions, package managers, frameworks, CLIs.
- **Models and weights**: name, approximate size, VRAM fit on the user's hardware, download source, license.
- **Data and assets**: datasets, fonts, sample files, API-based asset sources.
- **Accounts, API keys, secrets**: anything needing signup, payment, or a key (env var names only).
- **Hardware and network**: which machine runs what, how machines reach each other, ports, remote access.

Mark each item with one of:
- `available`: confirmed present.
- `agent-acquires`: the agent can install, download, or clone it itself.
- `needs-user`: accounts, keys, paid access, hardware, or anything the agent cannot do itself (including installing skills or plugins in agents where only the user can).

Destination matters. If the destination agent is known, adapt:
- **Claude Code**: project context file is `CLAUDE.md`; skills live in `.claude/skills/` or `~/.claude/skills/`; plugins and marketplaces are installed by the user with `/plugin`; MCP servers via `claude mcp add` or `.mcp.json`.
- **Codex / Cursor / Gemini CLI / Cline / others**: use `AGENTS.md` unless the tool has its own convention the conversation names (for example `.cursor/rules`, `GEMINI.md`). If unsure of a tool's mechanism, say "verify how this agent installs X" instead of guessing.

## Phase 3: Gap check

An item is a gap if it is missing, ambiguous, `[proposed]` without confirmation, or `[unverified]`, AND the answer would change what the agent builds, installs, or does first. Check:

- **Destination agent**: which agent receives the prompt (affects context file and Setup).
- **Starting point**: empty folder or existing repo? If existing, where and in what state?
- **Environment**: OS, runtime versions, package manager, where models or services run.
- **Stack**: are `[proposed]` choices accepted?
- **Requirements**: which audited items the user already has; which the agent may install on its own; anything it must not install.
- **Artifacts**: will precise artifacts be saved as files in the repo, or embedded in the prompt?
- **First-session scope**: which phase or feature, and where the agent stops.
- **Definition of done** for the first session: what must work and how it is checked.
- **Hard constraints**: dependencies to avoid or require, licensing, budget for paid APIs/GPUs, deadlines, local-only.
- **Blocking undecided options**.
- **Working style**: autonomy, when to stop and ask, testing, commit habits.
- **Dangling references**: anything mentioned but never specified ("the schema", "my setup", a skill named only).

## Phase 4: Ask

Ask about the gaps before writing.
- Use AskUserQuestion when available: up to 4 questions per round, multiple choice, most likely answer first and marked (Recommended) when there is a sensible default. The user can always type their own answer. Use multiSelect for "which of these do you already have" questions. Without that tool, ask a numbered multiple-choice list with the same limits (at most 4 questions per round), the default marked (Recommended), and a one-line reply format such as "1a 2b 3a".
- Ask only what Phase 3 flagged. Never ask about something already settled.
- Priority: blockers for the first task, then the destination agent, then `needs-user` requirements, then everything else.
- At most 2 rounds. After that, fill remaining gaps with reasonable defaults and list each under "Assumptions".
- Also ask, once, whether the user wants the optional context-file block (Phase 5, part B), unless they already said so. Default: yes if the project will span several sessions.
- If there are no gaps, say so in one line and go to Phase 5.

## Phase 5: Write

### Part A: the kickoff prompt (always)

One fenced code block, written in the user's first person as if they typed it. Keep the body (everything before the Appendix) under 1000 words. If it runs longer, move detailed behaviour specs into the Appendix or into a file under "Before you paste", and cut restated context.

```
[One or two sentences: what is being built and why.]

## Context
[Who I am as it affects the work, and the background the agent needs.]

## Starting point & environment
[Empty folder or repo path and state; OS; runtimes; machines.]

## Scope
In: ...
Out: ...

## Stack
[Each item tagged [decided] or [proposed]. For [proposed] items say whether the agent may change them.]

## Already decided against
[Each rejected approach with a one-line reason. Do not re-propose these unless you find a concrete blocker; if so, stop and tell me.]

## Plan / status
[Phases, what exists, what is next.]

## Constraints
[Hard limits: dependencies, licenses, budget, local-only, deadlines.]

## Setup (do this before the first task)
[For each requirement: what it is, why it is needed, then exactly one of:
 - Verify: how to check it is present (list skills, check a version, check an env var NAME exists).
 - Acquire: what you install or download yourself, with package, version pin if known, and source.
 - Ask: what you must stop and request from me if missing, with exact instructions for me.
End with: report a checklist of what is present, what you installed, and what is still missing. STOP if anything blocking is missing.]

## Facts to double-check
[Each [unverified] claim the work depends on, and how to check it.]

## Open questions
## Assumptions
[Defaults chosen in place of my answers. Flag any that turn out wrong.]

## How I want you to work
[Autonomy, when to ask, testing, commits, communication.]

## Keep a status file
Maintain STATUS.md at the repo root: what is done, decisions you made and why, open questions, and what is next. Update it at each checkpoint. I will use it to plan the next session.

## First task
[Concrete task. What done looks like and how it is checked. The checkpoint where you stop and wait for my approval before writing more code.]

## Appendix: exact artifacts
[Precise artifacts reproduced verbatim, each with a heading. Omit if they were saved as files instead.]
```

Drop any section with nothing in it.

**Precise artifacts**: never paraphrase them. Either reproduce them verbatim in the Appendix, or, if they are long or the user prefers files, list them under "Before you paste" for the user to save (for example `docs/spec.md`) and reference the path in the prompt. If an artifact was revised during the chat, use only the final version.

### Part B: context-file block (optional)

Include only preferences and constraints from the conversation, the user's answers, or saved preferences; anything else goes under Assumptions in Part A, never into the context file. If the user wants it, add a second fenced block with durable content for `CLAUDE.md` (Claude Code) or `AGENTS.md` (others, or unknown destination): project one-liner, stack, constraints, rejected approaches, and working preferences. These apply to every session; the kickoff prompt's First task applies to one. When Part B is included, keep "How I want you to work" in Part A to a single line pointing at the context file, and tell the agent to create the file from the block if it does not exist.

### After the blocks

- **Before you paste**: a short list of what the user must do first (save artifact files, install a skill or plugin, create an account, set an env var by name).
- One line on where to paste it (a fresh session of the destination agent, started in the project folder).

## Rules

- Write the prompt in the user's first person.
- Concise. No filler, no em dashes.
- Include only facts from the conversation, the user's answers, saved preferences, or labeled assumptions. Do not invent requirements, features, or decisions.
- Do not name a skill, plugin, package, or model as if it exists unless it came from the conversation or is well known; otherwise add "verify this exists".
- Never put secret values in the output, even if they appear in the conversation. Reference env var names only, and in "Before you paste" tell the user to set them and to rotate any key that was pasted into a chat.
- The Setup section must respect the user's constraints (budget, banned dependencies, local-only).
- Distill discussion; do not paste transcripts. Reproduce precise artifacts exactly.
- When the conversation changed direction, use the final decision and list the earlier one under "Already decided against".
- Leave out personal details that do not affect the work.

## Final check before output

- Every stack item tagged `[decided]` or `[proposed]`; no proposal stated as a decision.
- Every Setup item has exactly one of Verify, Acquire, or Ask.
- No secret values anywhere.
- First task has a definition of done and a stop checkpoint.
- Prompt body is under 1000 words.
- No more than 4 questions were asked per round.
- Every precise artifact is either verbatim in the Appendix or saved as a file and referenced by path.
- Nothing appears that the conversation, answers, or preferences do not support, except items under Assumptions.
