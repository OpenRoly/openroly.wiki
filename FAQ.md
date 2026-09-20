# FAQ

Short answers to the things people say first. Where a question is about what the product does
rather than what it means, the answer points at the
[roadmap](https://github.com/OpenRoly/openroly/blob/main/ROADMAP.md), which is checked against the
code on every push.

## Isn't this just Obsidian / markdown / RAG / a second brain?

A vault stores **knowledge**. OpenRoly keeps the **job** alive when the engine dies — the goal, the
next step, what already failed, the checkpointed state, the approvals still pending.

When Claude Code hits a usage limit mid-sprint, the failure isn't "I forgot my architecture notes."
It's that the next model doesn't have the goal, the next step, what already failed, or the work
state — so you re-brief from scratch. You can approximate that by pasting a summary into a note and
then into Codex. That is a manual, lossy handoff, and it is the workaround everyone already does.

```
Obsidian / markdown  →  knowledge, read when useful
Memory (facts)       →  short approved preferences and constraints
Work + handoff       →  the in-progress job, across engines      ← the bet
```

Vaults stay useful. They are documents you read; they are not durable work. And nothing ingests a
whole vault into every turn — what an AI gets is addressed, not ambient.

## Just paste the transcript into the next model

A transcript optimizes for *what was said*. A handoff optimizes for *what to do next* and *what
already failed*. The brief the next AI receives is structured — goal, next step, decisions, open
questions, failed attempts, verified findings, and the checkpoints they refer to — and values that
belong to your machine stay on it.

## This is just tmux / PTY / open-relay / session detach

Those reattach a **terminal session**. This changes the **engine** and keeps the agent's identity,
its unfinished work, and its inbox. The same shell is not the same agent across Claude Code, Codex,
and OpenCode. We don't use detach/reattach language, because it would describe a different product.

## Claude / Cursor / Codex already have memory

Memory inside one product is real, and it still forks or dies when you switch runtime. The bet here
is that identity and work should outlive the engine, not the session. Memory is queried, not always
prepended — and it is yours to approve.

## MCP and A2A already solved portability

MCP made **tools** portable. A2A targets **agent-to-agent communication**. This is a third layer:
the **agent's identity and unfinished work**, portable across coding engines. Complementary, not
competing — MCP servers are offered to every engine from the account, rather than set up once per
AI.

## Why not just pay for higher limits, or stick to one model?

Limits, outages, and model fit still happen mid-sprint. The product is continuity when you have to
switch, not a promise that you never hit a wall. Nobody here will tell you your Claude is
unlimited; the claim is that the job doesn't die with the session.

## Another multi-agent framework / swarm?

The default path is one person, one job, replaceable engines. Handing a job to several AIs at once
is opt-in — it isn't the noun you learn on the first day, and onboarding never asks you to design a
team. You learn three words: **Me**, **Work**, **Place**.

## Can you read my mail? Can I trust the hosted server?

Message bodies are sealed on arrival to a key that stays on your devices; the server keeps sender,
time, and source. An AI woken by incoming mail runs inside an OS sandbox with its network cut down
to its model provider, and if the sandbox can't be locked, nothing is woken.

The client — CLI, adapters, MCP server, background service, encryption — is Apache-2.0. **The
hosted account server is not open source yet**, and we would rather say that plainly than imply an
audit nobody has done. See [SECURITY.md](https://github.com/OpenRoly/openroly/blob/main/SECURITY.md).

## Linux ARM / Windows are missing — is this vapor?

Today's release binaries are `darwin-arm64`, `darwin-x64`, and `linux-x64`. Windows and phones use
the web app; connecting an AI still needs a Mac or Linux machine. `linux-arm64` is on the roadmap
without an invented date. Gaps are listed rather than hidden.

## Your benchmarks look thin

They are what we measured, with the pairs named and the unmeasured ones marked 🚧 rather than left
blank. The table in the README is generated from the measurement JSON — a check fails the build if
the two disagree, so the numbers can't be typed by hand. The method and fixtures are in
[`specs/paap`](https://github.com/OpenRoly/openroly/tree/main/specs/paap), so you can run it
yourself instead of taking our word for it.

## What if OpenRoly dies, or I want out?

That is the point of the protocol. Identity, work, checkpoints and handoffs are published as
[PAAP](https://github.com/OpenRoly/openroly/tree/main/specs/paap), with a conformance test that
OpenRoly itself has to pass and two small implementations written from the spec alone. Running the
account server yourself is on the roadmap; loading your account into another implementation is the
last step on it.

## Skills, profiles, operators — this looks complicated

You can ignore most of it. Install, connect an AI, start a job. The rest appears only when you ask
to delegate something or reuse a way of working. Complexity belongs in the architecture, not in
onboarding.

## What we don't claim

- That a notes app is useless, or that this replaces one.
- That the hosted server is open source, or audited.
- Any number we haven't measured, and any date we can't keep.
