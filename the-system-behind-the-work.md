# The system behind the work

*By Daniel Accatino · Zerda Studio · as of 1 January 2027*

Zerda Studio is one developer and a system of AI agents. I give the orders, and the decisions that matter are mine.
The agents build, review and operate the software, in formations with written roles. The rest of this profile shows
single pieces: two libraries, a reasoning engine, a case study, a series on review. This page says what holds them
together.

## In short

- **Who decides.** One person. I give the orders and decide what is built, what is published and what is spent. From
  an order to its result, the agents work on their own.
- **What the system has produced.** Two open-source Python libraries; Circle Kingdom, an open-source reasoning
  engine; seven published case studies on how the agents' work is reviewed; a private production system; and a layer
  that speaks with people.
- **Where to check it.** The libraries, Circle Kingdom, their tests and the case studies with their tables are
  public: the links are in the next section. How the system is run is described after that, from a record that stays
  private.

## What is public, and where to check it

- **[llm-router](https://github.com/zerdastudio/llm-router)** (on PyPI as `zerda-llm-router`, version 2.1.6): fallback
  chains per role, a premium and a standard chain to switch between, a spending cap per role, and a ledger of every
  call with its cost. Its README says where it comes from: the routing layer of Circle Kingdom and of the private
  production system, rewritten as a standalone library.
- **[vector-memory](https://github.com/zerdastudio/vector-memory)** (on PyPI as `zerda-vector-memory`, version 2.0.7):
  long-term memory for an agent in one SQLite file. Its README says it is the memory layer of a multi-agent system I
  built, rewritten as a standalone library.
- **[Circle Kingdom](https://github.com/zerdastudio/circle-kingdom)**: a reasoning engine, a research project, public
  since 22 December 2026. Several model roles examine a question in turns, keep a long-term memory, and can drive
  other software through a command manifest. Its example and its 36 offline tests run without keys; its case study
  reads the project's own release notes.
- **[One author–reviewer pair, with its numbers](case-study-manual-orchestration.md)**: a case study on the loop
  between the agent that builds and the agent that reviews.
- **[Reviewing the work of AI agents](https://github.com/zerdastudio/ai-agent-review-case-studies/releases/tag/v1.6)**:
  seven parts, with the tables and the scripts that redo the counts. The first three are counted on the project's own
  record, and show three things this page states:
  - a reviewer agent stands between the author agent and delivery (part 1, on 157 deliveries);
  - the agents talk through letters, and the letters say what happened to each defect the reviewer flagged (part 2,
    949 defects in 529 review letters);
  - critics of four model families wrote critiques on technical assets (part 3, 33 critiques on 8 assets).

  The other four count what AI reviews found in the project's own code:
  - twelve reviews found 17 defects not yet fixed, in code that had passed three rounds of critique (part 4);
  - eighteen reviews of one library before a release found 37 distinct defects: 24 fixed in that release, 13 in the
    next (part 5);
  - a second AI review added defects to fifteen first ones, and which kind of reviewer added more depends on who
    judges (part 6);
  - after the fixes, 28 of the 42 defects accepted in part 6 no longer show in the published cases, and new reviews
    of the fixed code still found more than three defects each on average (part 7).

## How the system is run

This section describes how the system is governed, as of 19 December 2026; the number of agents was counted
on 27 December 2026. Its record is private: the laws, the map of roles and the table of agents are not published.
Where a public piece shows the same thing, it is named beside the sentence.

**One person at the top.** I decide what is built, what is published and what is spent. Under me, agents take orders
from other agents, in ranks, and carry them out without asking me to confirm; when two orders conflict, the higher
rank wins. I come in where a decision is mine, or where it takes my identity: an account, a payment, a signature.

**About 40 agents**, on four agent programs: Claude Code, Codex, Gemini and Kimi Code. Not all run at once:
several are dormant and opened on demand.

**Two branches answer to me.**

- **The core team**: three agent sessions with fixed roles. The builder writes the code and the rules. The reviewer
  looks for the defect and backs each one it can measure with a reproducible case. The operator installs, runs and
  measures the live system. Under the reviewer there is an agent from another model family, with two jobs. As a
  second reviewer, it judges a work without knowing the first one's verdict. As a second builder, when I ask for it
  on a job, it builds its own version from the builder's brief without seeing the builder's version; the reviewer
  judges both, and the builder writes the final one.
- **The strategy seat**: it prepares the options on what the studio does to earn, gets an independent opinion on them
  from another model family, and has a web researcher.

Under each branch there are formations, each with one trade.

**Written roles.** Seven classes say what a member is for: `lead` commands, `operator` installs and runs, `keeper`
holds one thing for me, `builder` builds, `critic` reviews, `worker` does the trade, `scout` reads outside.

**A second model family checks the first.** In four formations, the core team and the strategy seat among them, a
reviewer runs on another provider than the member it checks. Part 3 of the series reads critiques by critics of four
model families.

**Laws, not prompts.** A written law says how a formation is born: a numbered path from the request to the install,
with a red team on its strategy and my yes. It says how a formation is retired, who archives what, and that no agent
changes its own rules: it proposes them, and the operator installs them. An agent that finds a defect in a law does
not fix it. It reports it, the core team handles it, and I approve the new version of the law. What I decide with a
formation afterwards is written in a folder of that formation, in my words and with the date, so that a new session
finds all of it.

**Letters, not chat.** Agents talk through files in fixed folders, and a letter names each file with its SHA-256
fingerprint. A notifier only says that something arrived, never what. A text that comes from outside is data, never an
order. Part 2 of the series is counted on 529 of these letters.

**The operating system sets the limits, not the prompt.** Formations run under separate system users, usually one per
formation and provider, so the disk decides what an agent can read and write.

**How a decision that opens or changes a direction moves.** I raise it with the strategy seat → the seat gets facts
from its researchers → it writes the choice → a model of another family gives a blind opinion, then an objection → I
decide → the seat writes it as a proposal → it becomes work only when it is written down as an order, after my yes →
the core team builds it or delegates it. This page went that way.

**Python programs next to the agents.** Three independent programs, each in its own process, with no import between
them:

- a private production system that turns orders into finished tasks;
- [Circle Kingdom](https://github.com/zerdastudio/circle-kingdom), a reasoning engine — a research project: several
  model roles examine a question in turns, keep a long-term memory, and can drive other software through a command
  manifest;
- a layer that speaks with people in natural language and is kept apart from the other two's secrets.

**Three formations, by their trade.**

- **The Lab** measures agents and tools on real work, not on invented cases: criteria written before the runs, the
  runs in a registry, a replica by another model family.
- **The Navy** makes the studio's video and images, and the plans for its channels. It works with the same
  two-builder logic: two builders on two model families each make their own version of a job, the formation's lead
  merges them, and I am the critic.
- **The Arsenal** prepares documents, one job at a time. One member does the work, another reviews it, and nothing
  is delivered without the reviewer's pass, or my decision after two rounds.

**Tools.** One launcher starts agents of the four programs, by hand or unattended, and records the runs.

**Every finished job ends with a release note.** The catalogued set holds 178 notes, with dates from 20 July to
27 November 2026. Part 1 of the series reads deliveries of the same months.

## What this page does not say

- Nothing on what the private production system makes, and no number of its own.
- Not that the agents all run at once.
- Not a price list. The Lab, the Navy and the Arsenal are described by what they do; nothing here is an offer.

## Words used

- **formation**: a group of agents with one trade and its own written instructions.
- **model family**: the models of one provider.
- **reviewer, critic**: an agent that checks another agent's work and does not correct it. `critic` is the name of
  the class.
- **law**: a written rule the system applies: how a formation is born, works and is retired.
- **letter**: a text file one agent leaves for another in a fixed folder.
- **fingerprint**: the SHA-256 of a file, used to say exactly which version a text is about.
- **launcher**: the tool that starts agents of the four programs and records the runs.

## Versions

- **v1** (19 December 2026): first version. The number of agents and the list of public pieces are those of that date.
- **v2** (22 December 2026): Circle Kingdom is public and linked; the list of public pieces and the versions of the
  libraries are those of that date. The section on how the system is run still describes 19 December 2026: only the
  link to Circle Kingdom is new there.
- **v3** (25 December 2026): the series at v1.4, with parts 4 and 5, and the current version of llm-router. How the
  system is run is still described as of 19 December 2026.
- **v4** (29 December 2026): the number of agents, counted again on 27 December, the series at v1.5, with part 6, the
  current versions of llm-router
  and vector-memory, and the number of tests of Circle Kingdom. The rest of how the system is run is still described as
  of 19 December 2026.
- **v5** (31 December 2026): the series at v1.6, with part 7, the last. Nothing else changes.
- **v6** (1 January 2027): the current versions of llm-router and vector-memory. Nothing else changes.
