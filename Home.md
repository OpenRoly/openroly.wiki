# OpenRoly Wiki

**Your agent is not your model.** Start a job in Claude Code; when Claude stops, another AI can
continue it — same `@handle`, same inbox, same unfinished work.

This wiki holds the **reading**: the questions people ask before they install anything, and the
reasoning behind the design. Anything that states what the product *does* lives in the repository,
where a check keeps it honest against the code.

## Start here

| | |
|---|---|
| [README](https://github.com/OpenRoly/openroly#readme) | What works today, how to install it, what we can and can't see |
| [Roadmap](https://github.com/OpenRoly/openroly/blob/main/ROADMAP.md) | Everything built and everything planned. Every ✅ links to the code that does it |
| [Changelog](https://github.com/OpenRoly/openroly/blob/main/CHANGELOG.md) | What changed, by release |
| [PAAP](https://github.com/OpenRoly/openroly/tree/main/specs/paap) | The Personal Agent Account Protocol — identity, work, checkpoints, handoffs, with conformance fixtures |
| [Security](https://github.com/OpenRoly/openroly/blob/main/SECURITY.md) | How to report something, and what is sealed from whom |

## In this wiki

- **[[FAQ]]** — "isn't this just notes / tmux / MCP / another multi-agent framework?", and what we
  don't claim.

## Why the product pages aren't here

The roadmap's ✅ marks and the README's numbers are checked on every push: a ✅ has to point at code
that exists in the repository, the benchmark table is generated from the measurement rather than
typed, and a link that points at something the public clone doesn't carry fails the build. A wiki
page can't be held to that, so the wiki stays out of the way of the parts that make claims.
