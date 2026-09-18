# recall — cross-tool memory that belongs to the user

## Problem

I work across a stack of AI coding tools every day: Claude Code, Claude Cowork, Gemini CLI, Google Antigravity, OpenAI Codex, Grok CLI, Cursor. Each one accumulates real knowledge about my projects — decisions, conventions, dead ends already explored — and each one keeps it in its own silo. Move from one tool to another and you start from zero: the context you spent an afternoon establishing in one assistant doesn't exist in the next.

## Constraint

- Every vendor ships memory scoped to its own ecosystem. That's rational for them and useless for anyone working across tools — and it means no vendor has an incentive to build consolidation.
- There are no export APIs for this. The raw material is on-disk session artifacts in incompatible formats: several distinct JSONL schemas, Markdown logs, SQLite databases with different layouts, and some encrypted blobs that simply can't be read.
- Scale is hostile in places. Cursor's global state database runs to multiple gigabytes; dumping it whole is not an option, so extraction has to be targeted SQL.
- Claude Code plugin updates wipe the plugin's cache directory, so any state the system depends on has to live outside the plugin's own install path.

## Solution & architecture

recall is a Claude Code plugin built around one idea: a single user-owned memory tree is canonical, and everything else feeds it. Per-source parsers cover every source above — Claude Code project JSONL, Cowork session containers, Gemini CLI chats and prompt logs, Antigravity's SQLite conversations and per-session brain artifacts, Codex rollout files, Grok prompt history, and Cursor's state database via targeted queries. A scheduled consolidation pass ties it together: a hook notices when consolidation is overdue, an agent scans the sources for sessions it hasn't seen, extracts durable facts and decisions, and merges them into the canonical memory files. A manifest records every processed session, so each pass is incremental.

```mermaid
flowchart LR
    cc[Claude Code JSONL] --> scan[Incremental scan]
    cw[Cowork sessions] --> scan
    gem[Gemini CLI logs] --> scan
    ag[Antigravity SQLite] --> scan
    cx[Codex rollouts] --> scan
    gk[Grok prompt history] --> scan
    cur[Cursor state DB] --> scan
    scan --> agent[Consolidation agent]
    agent --> mem[Canonical memory tree]
    mem --> read[Read by every new session]
```

The decisions that mattered:

1. **Consolidate to one store; don't sync between tools.** Pairwise sync across this many tools and formats is a quadratic mess with no owner. One canonical tree, fed from everywhere and readable from anywhere, turns it into a one-direction pipeline — and puts the user in possession of their own memory. That's the point: your memory belongs to you, not to each tool.

2. **Incremental by manifest.** With 158 sources in the live install, rescanning the world on every pass would be absurd. The manifest tracks what's been processed, and the multi-gigabyte stores only ever see targeted queries.

3. **Explicit skip rules over fake coverage.** Encrypted stores, telemetry files, and IDE internals are documented as skipped, with reasons. A memory system that silently half-reads its sources is worse than one that's honest about its edges.

## Evaluation

Coverage is measurable, so the plugin measures it: a status dashboard reports processed-versus-total sessions per source, flags memory files going stale, and surfaces gaps where one store holds knowledge another lacks. The live install spans 158 sources. The day-to-day evidence is quieter — context established once stops needing to be re-explained, in any tool.

## Outcome & attribution

Sole author, built because the problem was costing me time daily. recall ships in my Claude Code plugin marketplace, which stays private while I prepare it for public release. The live install and the memory it manages are private by nature — I'm happy to walk through the architecture live.
