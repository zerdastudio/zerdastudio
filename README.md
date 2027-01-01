# Daniel Accatino

**AI Systems Developer**

Zerda Studio · Realm of System Intelligence

I build systems with multiple AI agents, organized like a government. Security is built into the software architecture, and memory is reviewed before it's stored. I also build the software around them: Python programs that connect them to the tools you already use.

## What I've built

- **Agents from four providers, on Linux.** Formations of AI coding agents (Claude Code, Codex, Gemini, Kimi Code) run
  under their own system users, usually one per formation and provider, so the operating system, not the prompt, decides
  what a formation can read and write. Next to them, multi-agent programs in Python, each in its own process.
- **Written roles and hand-offs.** Who does what is written down. Agents hand work over through letters in fixed
  folders, and a letter names each file with its SHA-256 fingerprint, so every step leaves a record of the exact
  version it was about.
- **A review step on every change.** One agent builds, another reviews and backs each defect it can measure with a
  reproducible case, and I decide what is published. One author–reviewer pair, with its numbers:
  [case study](https://github.com/zerdastudio/zerdastudio/blob/main/case-study-manual-orchestration.md). Seven more
  counts of what that review does:
  [Reviewing the work of AI agents](https://github.com/zerdastudio/ai-agent-review-case-studies).
- **Python programs.** A private production system that turns orders into finished tasks, and
  [Circle Kingdom](https://github.com/zerdastudio/circle-kingdom), a reasoning engine — a research project: several
  model roles examine a question in turns, keep a long-term memory, and can drive other software through a command
  manifest.

What holds these pieces together, who decides, and where each one can be checked:
[The system behind the work](https://github.com/zerdastudio/zerdastudio/blob/main/the-system-behind-the-work.md).

## Open-source libraries, MIT-licensed, on GitHub and PyPI, with tests

- [llm-router](https://github.com/zerdastudio/llm-router) ([PyPI](https://pypi.org/project/zerda-llm-router/)):
  fallback chains per role, a per-role spending cap, and a ledger of every call with its cost. 799 offline tests, run
  in CI.
- [vector-memory](https://github.com/zerdastudio/vector-memory)
  ([PyPI](https://pypi.org/project/zerda-vector-memory/)): long-term memory for an agent in one SQLite file.
  426 offline tests, run in CI.

```bash
pip install zerda-llm-router zerda-vector-memory
```

Based in Italy · English and Italian
