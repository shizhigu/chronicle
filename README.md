<p align="center">
  <img src="./assets/banner.svg" alt="Chronicle" width="100%"/>
</p>

<h1 align="center">Chronicle</h1>

<p align="center"><b>Describe a world in plain language. Watch AI characters act it out under typed rules and their own governance.</b></p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license"/></a>
  <a href="https://bun.sh"><img src="https://img.shields.io/badge/runtime-Bun-f9f1e1?style=flat-square&logo=bun&logoColor=black" alt="Bun"/></a>
  <img src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript strict"/>
  <a href="https://github.com/shizhigu/chronicle/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/shizhigu/chronicle/ci.yml?style=flat-square&label=CI" alt="CI status"/></a>
  <img src="https://img.shields.io/badge/tests-718%20passing-4c1?style=flat-square" alt="718 tests passing"/>
</p>

---

## What it is

Chronicle is a local, CLI-first framework for multi-agent social simulations. You describe a scenario in plain language ("three elders compete to succeed a dying king"). An LLM compiler turns it into typed agents, locations, groups, actions, and rules. The engine then runs the world one tick at a time while each character, backed by its own AI agent, observes, decides, and acts.

It is a configurable substrate rather than a fixed game. The scenario, the cast, the rules, and any mid-run change are all natural language. Rules compile into three tiers: hard (engine-enforced and impossible to violate), soft (norms whose violations are logged and carry social cost), and economic (per-action costs). Every tick is appended to an event-sourced SQLite log, so a run replays deterministically and can be forked at any point.

```bash
bun x chronicle create-world --desc "8 survivors on a raft, 3 days of water, one map to land"
bun x chronicle run <worldId> --ticks 30 --live
```

## Agent design

Each character is its own persistent agent with its own tool loop. How the pieces fit:

- The engine (`packages/engine/src/engine.ts`) runs an autonomous tick loop. Each tick it builds a per-character observation, runs a deterministic activation pre-filter that skips an agent when nothing near it changed (no LLM call), then lets each active agent take a turn in parallel from the same world snapshot, and resolves the resulting actions deterministically into the event log.
- Each character is a persistent [pi-agent](https://github.com/badlogic/pi-mono) instance (`packages/runtime/src/agent-pool.ts`). A turn runs the agent's own tool loop: the model iterates tool calls until it commits an action. A `beforeToolCall` hook enforces the world's rules and rejects invented tool names before they take effect; `afterToolCall` records the result and streams it to observers.
- Actions are typed tools compiled from the world: `observe`, `speak`, `think`, memory edits, governance moves (`form_group`, `propose`, `vote`, and so on), plus any scenario-specific tools.
- Memory is a plain markdown file per character that the agent curates itself through `memory_add` / `memory_replace` / `memory_remove`. It is injected into the system prompt as a frozen snapshot at session start (cheap and cache-friendly) and re-synthesized during periodic reflection cycles. No embeddings, no RAG.
- Governance lets agents change the world through legitimate procedure. Groups form, proposals go to a vote, consensus, decree, or lottery, and an adopted proposal executes the same typed `Effect` kinds that a human "god" intervention uses. A rule change invalidates the enforcer cache on the next tick.

Model access goes through pi-agent, so any supported provider works (Anthropic, OpenAI, or a local server via LM Studio, Ollama, or vLLM) with no code change. Each character can run a different model, and heavier reflection turns can use a stronger one.

## Quick start

Requires [Bun](https://bun.sh) 1.1 or newer.

```bash
git clone https://github.com/shizhigu/chronicle
cd chronicle
bun install
bun run build
bun x chronicle            # interactive first-world walkthrough
```

Then drive a world directly:

```bash
bun x chronicle create-world --desc "5 co-founders, one runway, ship before the money runs out"
bun x chronicle run <worldId> --ticks 50 --live
bun x chronicle dashboard <worldId>            # 2D map + live event feed in the browser
bun x chronicle fork <worldId> --at-tick 20 --desc "what if the CTO quit"
```

## Claude Code integration

Chronicle ships a Claude Code skill (`.claude/skills/chronicle/SKILL.md`). With it linked, you can steer a running world in plain language ("make Carol paranoid", "the council should meet", "a storm hits"), and Claude Code maps that to the right CLI call, including `apply-effect` for structural changes that land on the next tick.

```bash
mkdir -p ~/.claude/skills/chronicle
ln -sf "$(pwd)/.claude/skills/chronicle/SKILL.md" ~/.claude/skills/chronicle/SKILL.md
```

## Status

v0.1.0-alpha. 718 passing tests across 70 files, CI on Linux, macOS, and Windows, 14 ADRs.

Working: world compilation, the tick loop, three-tier rules, the governance layer (groups, proposals, votes, authority, effects), file-backed memory and reflection, activation gating, provider resilience (typed retry with backoff and a multi-key credential pool), about two dozen CLI commands, and export / import / fork of portable `.chronicle` archives.

Rougher edges: the dashboard has a live 2D map and event feed, but the replay and highlight-reel views are still stubs. Deterministic resolution currently sorts by agent id; richer priority and seed-based tiebreaks are planned. Token accounting is a coarse character-based estimate until real usage is plumbed through from the provider. It is early, but it runs end to end.

## Documentation

| Doc | What's in it |
|---|---|
| [DESIGN.md](./DESIGN.md) | Overall design and vision |
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System architecture |
| [docs/AGENT_RUNTIME.md](./docs/AGENT_RUNTIME.md) | How characters are implemented |
| [docs/RULE_COMPILER.md](./docs/RULE_COMPILER.md) | Natural language to typed rules |
| [docs/CLI.md](./docs/CLI.md) | Full CLI reference |
| [docs/adr/](./docs/adr/) | 14 architecture decision records |

## License

MIT. See [LICENSE](./LICENSE).
