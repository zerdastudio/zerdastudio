# Daniel Accatino

I build AI systems that run like a kingdom: one human gives the orders, and squads of agents carry them out,
commanding other squads within ranks held by written laws and system permissions.

**What I've built**

- **A hybrid system.** Squads of AI coding agents from four providers (Claude Code, Codex, Gemini, Kimi) on Linux, and
  independent multi-agent programs in Python, each in its own process.
- **Laws, not prompts.** Written laws set who does what, and system permissions decide what each squad can touch:
  squads run under separate system users on Linux, so the operating system, not the prompt, decides what a squad can
  read and write. Small matters are settled inside the system by its laws; what reaches me is the result of my orders,
  and the decisions that matter.
- **Separate roles, with a record.** One builds, another criticises and proves each defect, another installs and runs.
  Squads talk through written letters in fixed places, so every step leaves a record. One squad's author–critic loop,
  with its numbers: [case study](https://github.com/zerdastudio/zerdastudio/blob/main/case-study-manual-orchestration.md).
- **Python programs.** A connected system that turned orders into finished tasks, and Circle Kingdom (Kingdom 2), a
  reasoning engine: several model roles examine a question in turns, keep a long-term memory, and can drive other
  software through a command manifest, as it has done end to end.
- **Months of work, written down.** One squad's release notes run from July to November 2026.

**Open-source libraries on GitHub and PyPI, with tests**

- [llm-router](https://github.com/zerdastudio/llm-router): fallback chains, a spending cap, a ledger of every call.
- [vector-memory](https://github.com/zerdastudio/vector-memory): long-term memory for an agent in one SQLite file.

```bash
pip install zerda-llm-router vector-memory
```

**What I can build for you**

- Squads of AI coding agents working on your project (Claude Code, Codex, Gemini, Kimi Code), with fixed roles,
  written hand-offs and a review step.
- API integrations with several AI providers, with fallback between them, a spending cap and a log of what every call
  costs.
- Long-term memory for an AI agent.
- Python automation: scripts and services that call and coordinate external platforms.

**Contact:** contact.zerdastudio@gmail.com · based in Italy · English and Italian
