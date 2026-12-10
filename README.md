# Claude Code Skills

Personal [skills](https://code.claude.com/docs/en/skills) for common Claude Code workflows. Each lives in `skills/<name>/SKILL.md` and runs when you type `/<name>`; some can also be invoked by Claude on its own when relevant.

See also the companion [Codex skills repository](https://github.com/lacerbi/dotcodex).

## Skills

| Skill | Description | Invoke | Comments |
|-------|-------------|--------|----------|
| [`/plan <task>`](skills/plan/SKILL.md) | Explore the project and create a detailed plan before execution | Explicit | Alternative to built-in plan mode (which it shadows); doesn't enter it, probing allowed |
| [`/task <description>`](skills/task/SKILL.md) | Create a live task checklist that tracks progress in real-time | Auto | - |
| [`/deepthink <problem>`](skills/deepthink/SKILL.md) | Deep analysis using parallel Opus agents with iterative refinement | Explicit | Mimics [GPT 5.x Pro](https://platform.openai.com/docs/models/gpt-5-pro) or [Gemini](https://blog.google/products/gemini/gemini-2-5-deep-think/) parallel/deep thinking modes |
| [`/files <task>`](skills/files/SKILL.md) | Identify the essential context files to read before starting a task | Explicit | - |
| [`/load <files>`](skills/load/SKILL.md) | Read files in full without summarization | Auto | Uses [`toks`](https://www.npmjs.com/package/toks) for token counting |
| [`/audit <files>`](skills/audit/SKILL.md) | Analyze files for quality, consistency, and codebase integration | Explicit | - |
| [`/doublecheck [focus]`](skills/doublecheck/SKILL.md) | Verify all changes meet requirements and preserve correctness | Auto | - |
| [`/triage <feedback>`](skills/triage/SKILL.md) | Investigate feedback, validate issues, fix confirmed problems when requested | Explicit | - |
| [`/handoff`](skills/handoff/SKILL.md) | Make work resumable from a clean checkout: commit/push, record in-flight async work, flag what isn't durable | Explicit | - |
| [`/wakeup <times> [instruction]`](skills/wakeup/SKILL.md) | Set timers that wake the session at the given times to start or resume work: overnight, when something outside is ready, or after the usage limit resets | Explicit | Timers live only in the running session. For the usage limit, set them before starting the task, for times after the reset |
| [`/hpc`](skills/hpc/SKILL.md) | Launch and manage jobs on the HPC cluster | Explicit | Requires the `hpc` launcher tool |
| [`/decision-board`](skills/decision-board/SKILL.md) | Put the points to decide on a private claude.ai page, answered and settled round by round | Auto | Needs the Artifact tools; offered in one line first |
| [`/plain-english [file or text]`](skills/plain-english/SKILL.md) | Find "Claudish", English that only its writer can follow (words in private senses, labels the reader can't decode, compressed sentences, metaphors). Claude fixes its own drafts and texts it was asked to edit, and suggests rewrites for other text, keeping the meaning | Auto | `/doublecheck` uses its two checks by a fresh agent on long or important documents: one finds what a new reader can't follow, the other finds changes of meaning in rewrites |

**Invoke**: *Auto* skills may be triggered by Claude when relevant; *Explicit* skills run only when you call `/<name>` (or ask for them) — they set `disable-model-invocation: true` or are explicit-only by convention.

## Scripts

| Script | Description |
|--------|-------------|
| [`bin/read-files`](bin/read-files) | Analyzes files and outputs reading instructions (chunking large files) |

## Usage

```
/plan implement user authentication
/task refactor the payment module
/deepthink should we use microservices or monolith?
/files add a caching layer to the API
/audit src/components/
/doublecheck authentication logic
/plain-english docs/design.md
/triage "the login button doesn't work on mobile"
/load src/config.ts src/utils.ts
/handoff
/wakeup 23:05, 4:10am
```

## Adding a skill

Skills are published one at a time. A new `skills/<name>/` is ignored by default —
add `!skills/<name>/**` to `.gitignore` to publish it. This keeps skills that carry
machine paths, hostnames, or private-project details local unless you opt in.

## Global instructions

[`CLAUDE.md`](CLAUDE.md) holds the user-level instructions Claude Code loads in every
local session.

## Remote environments

[`remote/`](remote/) holds the config for Claude Code's cloud containers and
environments. [`remote/setup.sh`](remote/setup.sh) is the environment setup script:
it clones this repository and installs the skills (minus `/hpc`, whose launcher is
not available there), `bin/read-files` with its `toks` dependency, and
[`remote/CLAUDE.md`](remote/CLAUDE.md) as the global `~/.claude/CLAUDE.md`.
Every step is soft, so a failed install never blocks the session from starting.

`remote/CLAUDE.md` is the root `CLAUDE.md` adapted for the cloud. It leaves out the
Windows shell notes, the one-heavy-compute-agent rule, the Codex agents, Gemini
agents and memory sections and the HPC launcher location, adapts the Python environment rules to
cloud VMs, and adds one rule of its own: Codex models named in requests or plans run
as Claude models. A rule that applies in both places has to be edited in both files.

## License

[MIT](LICENSE)
