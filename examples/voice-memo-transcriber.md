# Example: voice-memo transcriber

A real run of `plan-to-agent-handoff` (Claude Code CLI, `claude -p`, 30 Nov 2026). The skill was given the planning chat below; because `-p` mode has no AskUserQuestion, it asked its questions as a numbered list. Its replies are pasted verbatim; only the code fences were changed to `~~~~` so they nest in this file.

## 1. Input: the planning chat

> User: I record voice memos on my phone and want them transcribed automatically on my desktop. Windows 11, RTX 3060 12GB. Everything must stay local, no cloud APIs.
>
> Assistant: You could use faster-whisper with the large-v3 model, which should fit in 12GB. A folder watcher picks up new files from a synced folder and transcribes them, and a local LLM via Ollama writes a summary. Output as Markdown next to the audio.
>
> User: Whisper yes. I tried Ollama before and it was flaky on my machine, skip summaries for v1. My phone already syncs to D:\Sync\VoiceMemos with Syncthing. Python is fine, I use uv.
>
> Assistant: Then v1: watch the folder, transcribe new .m4a files, write &lt;name&gt;.md with the transcript and timestamps. Maybe use watchdog for the watcher.
>
> User: Sounds good. Output format: a "# &lt;date> &lt;time&gt;" title, then paragraphs, with [mm:ss] at the start of each paragraph.

## 2. The skill's questions

Using plan-to-agent-handoff to turn this chat into a kickoff prompt. Some answers would change what the agent builds first, so I need these before I write it. Reply with the numbers and letters, for example "1a 2b 3a…".

**1. Which coding agent will receive the prompt?**
- a) Claude Code (Recommended)
- b) Codex
- c) Cursor
- d) Other (name it)

**2. Where does the project start?**
- a) A new empty folder. Tell me the path, or I'll assume `C:\dev\voice-memo-transcriber` (Recommended)
- b) An existing repo (give the path and say what's in it)

**3. Where does the date and time in the `# <date> <time>` title come from?**
- a) The recording timestamp in the filename, with the file's modified time as a fallback (Recommended). Paste an example filename from your phone if you can.
- b) The file's modified time only
- c) The recording time stored in the .m4a metadata
- d) Something else

**4. How should the transcript be split into paragraphs?**
- a) Start a new paragraph after a pause longer than about 2 seconds, merging Whisper segments in between (Recommended)
- b) One paragraph per Whisper segment
- c) Fixed chunks of time, such as every 60 seconds

**5. Model and language** (the chat suggested faster-whisper large-v3 but you never confirmed it):
- a) faster-whisper large-v3 on CUDA, language detected automatically (Recommended)
- b) Same model, English only
- c) Let the agent benchmark large-v3 against a smaller model on your memos and pick one

**6. How should the watcher run, and what about memos already in the folder?**
- a) I start it by hand. On startup it transcribes any .m4a without a matching .md, then keeps watching (Recommended)
- b) Same as (a), and it also runs automatically at login (Task Scheduler or Startup folder)
- c) It only handles new files and ignores the backlog

**7. Do you know if CUDA and cuDNN are installed and working for Python on this machine?**
- a) Not sure. The agent should check and tell me exactly what to install if anything is missing (Recommended)
- b) Yes, they work
- c) No. The agent may install the pip CUDA packages (nvidia-cublas/cudnn) into the venv

**8. How should the agent work?**
- a) Use git and commit at each working step, write unit tests for the formatting and paragraph logic, and stop for my approval after the first end-to-end transcription (Recommended)
- b) More autonomy: build all of v1, then report back
- c) Something else

**9. Do you also want a `CLAUDE.md`/`AGENTS.md` block with the lasting project rules?**
- a) Yes (Recommended)
- b) No, just the kickoff prompt

## 3. Answers given

`1a 2a but use D:\dev\memo-transcriber 3a (files look like 'Recording 2026-11-28 08.14.32.m4a') 4a 5a 6a 7a 8a 9a`

## 4. Output

> Note: the line "Ask before adding dependencies outside the stack above" in the CLAUDE.md block below was never stated by the user. This run is why the skill now limits the context file to stated preferences.

I have everything I need. Below is the kickoff prompt, followed by the `CLAUDE.md` block.

~~~~
I want a local Windows tool that watches the folder my phone syncs voice memos into, transcribes each new .m4a with Whisper on my GPU, and writes a Markdown transcript next to the audio. Everything must stay on my machine.

## Context
I record voice memos on my phone. Syncthing already syncs them to my desktop. I'm comfortable with Python and use uv. This is v1, so keep it small and solid.

## Starting point & environment
- New empty folder: D:\dev\memo-transcriber (create it and run git init)
- Windows 11, NVIDIA RTX 3060 12GB
- Python managed with uv
- Watched folder: D:\Sync\VoiceMemos (Syncthing-managed, already working)

## Scope
In: watch D:\Sync\VoiceMemos for new .m4a files, transcribe them, write <name>.md next to each audio file, and process the backlog at startup.
Out: summaries or any LLM post-processing, cloud APIs of any kind, running at login (I start it by hand for now), and any UI.

## Stack
- [decided] Python, managed with uv
- [decided] Whisper for transcription, running locally
- [decided] faster-whisper with the large-v3 model on CUDA, language detected automatically
- [decided] watchdog for the folder watcher
- [proposed] compute_type float16. You may change this if VRAM or speed calls for it; tell me why.

## Already decided against
- Ollama / local LLM summaries: it was flaky on my machine. Not in v1.
- Any cloud transcription API: everything must stay local.
Don't re-propose these unless you hit a concrete blocker. If you do, stop and tell me.

## Behaviour
1. On startup, find every .m4a in D:\Sync\VoiceMemos that has no matching .md and transcribe it. Then keep watching.
2. Ignore Syncthing temp files and other non-.m4a files. Only process a file once it has finished syncing: handle the rename/move events Syncthing produces, and wait until the file size stops changing before reading it.
3. Load the model once and reuse it. Process files one at a time through a queue.
4. Write the transcript to a temporary file, then rename it to <name>.md, so a half-written .md never exists. If transcribing a file fails, log it and keep running.
5. Title date and time: parse them from the filename. My phone names files like `Recording 2026-11-28 08.14.32.m4a`. If the name doesn't match, fall back to the file's modified time.
6. Paragraphs: merge consecutive Whisper segments, and start a new paragraph when the gap between segments is longer than about 2 seconds. Make the threshold a constant or config value. Each paragraph starts with [mm:ss], taken from its first segment's start time.

## Constraints
- Local only, no network calls at runtime. Downloading the model once from Hugging Face is fine.
- No paid services.

## Setup (do this before the first task)
- uv: Verify with `uv --version`.
- Python: Acquire through uv (`uv init`, `uv python pin` to 3.11 or 3.12, whichever faster-whisper and ctranslate2 currently support on Windows).
- faster-whisper and watchdog: Acquire with `uv add faster-whisper watchdog`.
- GPU, CUDA and cuDNN: Verify `nvidia-smi` works. Then check that ctranslate2 sees CUDA (`ctranslate2.get_cuda_device_count()`) and that a tiny test transcription on "cuda" actually runs (missing cuBLAS/cuDNN DLLs usually only fail when inference starts). If it fails, Ask: tell me exactly what is missing and the options (for example the nvidia-cublas-cu12 / nvidia-cudnn-cu12 pip packages in the venv vs a system install). Don't install system-wide CUDA yourself.
- large-v3 weights (about 3 GB): Acquire. faster-whisper downloads them on first use. Tell me the cache location.
- Audio decoding: Verify that faster-whisper decodes .m4a without a system ffmpeg (it should use PyAV). If not, Ask.
- Sample audio: Verify that D:\Sync\VoiceMemos contains at least one real memo. Read only, and don't modify or move my audio.
- If an install hangs on a package index: my machine has a pip config that points at an NVIDIA index and stalls. For pip, PIP_CONFIG_FILE=NUL fixes it. Check whether uv is affected too.
When you're done, report a checklist: what was present, what you installed, what is still missing. STOP if anything blocking is missing.

## Facts to double-check
- Which cuDNN/cuBLAS versions the current ctranslate2 wheel needs on Windows.
- That large-v3 in float16 fits comfortably in 12 GB, and how fast it runs on a typical memo.
- How Syncthing writes incoming files on Windows (temp name, then rename?), so the watcher reacts to the right event.

## Open questions
- None blocking.

## Assumptions
- Title format: `# 2026-11-28 08:14` (ISO date, 24-hour HH:MM). Tell me if you think seconds should be included.
- Timestamps past 60 minutes keep counting minutes, for example [75:02].
- The .md files will sync back to my phone through Syncthing. That's fine for v1.

## How I want you to work
Follow CLAUDE.md. Create it from the block I give you if it doesn't exist.

## Keep a status file
Maintain STATUS.md at the repo root: what is done, decisions you made and why, open questions, and what is next. Update it at each checkpoint. I will use it to plan the next session.

## First task
1. Do the Setup and report the checklist.
2. Build the transcription core as a CLI that transcribes one file and writes its .md: filename date parsing with the mtime fallback, paragraph merging, and Markdown formatting. Unit-test the parsing, paragraph and formatting logic with fake segments (no GPU needed for those tests).
3. Run it end to end on one real memo, writing the output to a scratch folder rather than D:\Sync\VoiceMemos. Show me the resulting Markdown plus the time and VRAM used.
STOP there and wait for my approval before building the watcher and backlog processing.

Done for this session means: tests pass, one real memo is transcribed correctly in the exact format below, and STATUS.md is updated.

## Appendix: exact artifacts

### Output format (<name>.md)
# <date> <time>

[mm:ss] First paragraph text...

[mm:ss] Next paragraph text...

### Example input filename
Recording 2026-11-28 08.14.32.m4a
~~~~

~~~~markdown
# CLAUDE.md

## Project
memo-transcriber: a local Windows tool that watches D:\Sync\VoiceMemos (Syncthing) for new .m4a voice memos, transcribes them with faster-whisper large-v3 on an RTX 3060 12GB, and writes <name>.md next to each audio file.

## Stack
- Python, managed with uv (uv add / uv run)
- faster-whisper, large-v3, CUDA, language detected automatically
- watchdog for folder watching

## Constraints
- Local only. No cloud APIs and no network calls at runtime (one-time model download is OK).
- Never modify, move or delete audio files in D:\Sync\VoiceMemos.
- Write .md files atomically (temp file, then rename).

## Output format
"# <date> <time>" title taken from the filename (`Recording YYYY-MM-DD HH.MM.SS.m4a`, falling back to the file's mtime), then paragraphs separated by blank lines. Each paragraph starts with [mm:ss]. A new paragraph starts after a pause of about 2 seconds or more.

## Decided against
- Ollama / LLM summaries (flaky on this machine; not in v1)
- Cloud transcription APIs

## Working preferences
- Use git and commit at each working step with clear messages.
- Unit-test the pure logic (filename parsing, paragraph merging, formatting) without the GPU.
- Stop for my approval at the checkpoints the task names. Ask before adding dependencies outside the stack above.
- Keep STATUS.md current: done, decisions and why, open questions, next.
- If pip stalls on an NVIDIA package index, set PIP_CONFIG_FILE=NUL.
~~~~

**Before you paste:**
- Make sure `D:\Sync\VoiceMemos` has at least one real memo for the test run.
- That's all. The agent creates `D:\dev\memo-transcriber`, `CLAUDE.md` and `STATUS.md` itself.

Paste the first block into a new Claude Code session started in `D:\dev`. If you create `D:\dev\memo-transcriber` first, start the session there instead.
