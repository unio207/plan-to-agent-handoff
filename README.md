# plan-to-agent-handoff

<em>An agent skill that turns a planning chat into one paste-ready kickoff prompt for a fresh coding-agent session.</em>

You plan in a chat (Claude.ai, say), then start Claude Code, Codex or Cursor with none of that context. This skill writes the first message for that new session. It asks you only about what is still undecided, and the prompt it writes ends at a checkpoint where the agent stops for your approval.

## Demo

<a href="docs/media/demo.mp4"><img src="docs/media/poster.png" width="800" alt="Video poster: the Stack and Already decided against sections of a generated kickoff prompt, with [decided] and [proposed] tags highlighted"></a>

<sub>36 s, no audio. Every line of prompt text on screen is copied from the real run in <a href="examples/voice-memo-transcriber.md">examples/</a>; only the labels were added.</sub>

## Install

```bash
npx skills add unio207/plan-to-agent-handoff
```

Or as a Claude Code plugin (2.1.275+), inside a session:

```
/plugin install plan-to-agent-handoff --marketplace unio207/plan-to-agent-handoff
```

On older versions: `/plugin marketplace add unio207/plan-to-agent-handoff`, then `/plugin install plan-to-agent-handoff@unio207-handoff`.

For Claude.ai, zip `skills/plan-to-agent-handoff/` and upload it under Settings > Capabilities > Skills.

## Use

At the end of a planning chat, say "hand this off to Claude Code", "write me a kickoff prompt", or run `/plan-to-agent-handoff`. Answer its multiple-choice questions, then paste the first output block as the first message of a new agent session.

## What the prompt contains

- **Stack tags:** each stack item is marked `[decided]` (you confirmed it) or `[proposed]` (the assistant suggested it).
- **Already decided against:** rejected options with their reasons, so the agent doesn't suggest them again.
- **Setup checklist:** every skill, MCP server, library, model, key and hardware need gets exactly one action. *Verify* means check it's there, *Acquire* means the agent installs it, *Ask* means stop and ask you.
- **First task:** a definition of done and a STOP checkpoint. The agent keeps a `STATUS.md` you can bring back to your next planning chat.
- **Optional context file:** a `CLAUDE.md` / `AGENTS.md` block for preferences that apply to every session.

The skill is instructed to use env var names, never secret values. Exact artifacts (schemas, output formats) are reproduced verbatim in an appendix, not paraphrased.

**Example:** [one real run](examples/voice-memo-transcriber.md), showing the planning chat, the questions the skill asked, and the full output (prompt body: 965 words; the skill caps it at 1000). The run showed two flaws that have since been fixed in the skill. It asked 9 questions at once, so text-mode questions are now capped at 4 per round. Its CLAUDE.md block also added a preference ("Ask before adding dependencies") that nobody had stated; the context file now takes only stated preferences.

## License

MIT
