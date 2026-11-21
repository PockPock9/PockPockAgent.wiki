# R&D Research

This is the index for PockPock Agent's research-and-development work: deep research into running local AI efficiently on a consumer PC, into making a local agent pick the right tool without burning its whole context window on tool schemas, and into sequencing work so a small local model can execute it — a strong planner breaks a task into small sequential subtasks with checkable done-conditions, and the small model runs one step at a time.

Hardware in scope throughout: **NVIDIA RTX 4070 12 GB VRAM, AMD Ryzen 7, 32 GB RAM, Windows with WSL2**. App in scope: PockPock Agent — Python FastAPI backend, Electron UI, local Ollama models, OpenClaw / NemoClaw agent modes, MCP servers, 40+ tools.

## Pages

- [[Local AI Efficiency|Local-AI-Efficiency]] — Parts 1 and 2 combined: runtimes, MoE offloading, quantisation, speculative decoding, model picks for the RTX 4070, agent-loop hygiene, hardware and OS.
- [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]] — retrieval-augmented tool calling: progressive disclosure, hybrid retrieval, index design, eval harness, architecture, risks.
- [[Plan-and-Sequence|Plan-and-Sequence]] — a design, not a research pass: a strong planner decomposes work into 5–15 sequential subtasks with typed done-conditions, a small local executor runs one step at a time with a code-first verifier between steps, and only a ≤400-token state capsule passes forward. Builds on both plans above.
- [[Critical Review|Critical-Review]] — an honest review of both plans, what is solid, what is shaky, what neither plan fixes, and the combined priority order.

## How to read the numbers

Every figure in these pages carries an evidence tier. Do not quote a number without its tier.

| Tier | Meaning |
|---|---|
| ✅ Benchmark / peer-reviewed | Published benchmark or paper with reproducible numbers. |
| 🏭 Vendor | The vendor's own blog, docs, model card, or a single-example vendor measurement. |
| 👥 Community / practitioner | A repo, blog, or eval by an individual — directionally useful, not proof. |

**The rule that governs all of it:** a number is not real for this machine until it is measured on this machine with `llama-bench` / `llama-server` timings and PockPock's own tool-calling tasks. Most tok/s figures here are community measurements or vendor claims on other hardware, not benchmarks on the target RTX 4070. Treat them as directional, not as promises. Token/s figures vary ±20–30% with driver, RAM speed, context, and build.

## The combined priority order

From [[Critical Review|Critical-Review]] — the order to work the two plans in as one programme:

1. **The `think: false` fix** — cheapest win. Stop Qwen's thinking trace eating the whole generation on tool-call and JSON turns. Already filed as issue #86. **Done in PR #93 (merged 2026-11-17)** — see Implementation status below.
2. **Tool-RAG: eval harness and progressive disclosure** — build the eval first, then retrieve only the 5–8 tools a turn needs instead of handing the model every schema. **Done in PR #93 (merged 2026-11-17)** — see Implementation status below.
3. **Test Qwen3.6 on this PC for real numbers** — measure with `llama-bench` and PockPock's own tool-calling tasks before committing to the model swap.
4. **FreeToken and MTP as experiments only** — promising, unproven on this machine; test in a lane, do not build the production path on them.

## Implementation status — PR #93 (merged 2026-11-17)

Both plans' code changes are implemented on branch `feat/tool-rag-local-efficiency` (PR [#93](https://github.com/PockPock9/PockPockAgent/pull/93), merged 2026-11-17 by squash merge; main head `2a0c210`): the `think: false` fix (priority item 1), Tool-RAG Phases 1–4 with the eval harness (priority item 2), model routing for simple tasks, longer Ollama keep-alive (30m) and larger default context (16K), and experiment scripts for FreeToken / MTP / MoE offloading on the RTX 4070 PC. Measured: backend 334/334 tests pass, desktop 41/41, eval Recall@5 0.992 on 131 cases (0.990 on the 97 real requests), schema tokens −36%. Not verified live: the dense-embedding path, `search_tools` hydration and compaction in a real agent run, and CI status on the new commit. **The shared blind spot still stands**: the planner 111-second timeout and the executor zero-tools bug were explicitly out of scope for this implementation and are still unfixed. Priority items 3 (measure Qwen3.6 on the real PC) and 4 (FreeToken / MTP experiments) remain open. Detail lives on the two plan pages.

Since then: PR #94 (plan-and-sequence) is merged (main head `ba42e61`), and PR #95 (agentic Phase 1: eval harness, skill memory, verifier) is open, not merged.

## Source reports

- Local AI efficiency, Part 1 — read 2026-11-17. Ollama = llama.cpp, MoE offloading, quantisation knee, model picks.
- Local AI efficiency, Part 2 — read 2026-11-17. What is new in 2026 beyond Part 1: Qwen3.6-35B-A3B, FreeToken, MTP / DFlash2, the FP4-on-Ada trap, agent-loop hygiene.
- RAG for tool calling — read 2026-11-18. Tool retrieval, progressive disclosure, hybrid retrieval, ToolScope, TinyAgent, sqlite-vec, eval harness.
- Plan-and-sequence design — written 2026-11-17, from Kan's idea. A design, not a research pass: planner/executor split, subtask schema with typed done-conditions, code-first verifier, state capsule, gated build sequence. Token figures were design targets at writing time; P1 has since measured them (max step prompt 390 tokens, capsule max 109) and PR #94 is merged.

## Where plan-and-sequence fits

[[Plan-and-Sequence|Plan-and-Sequence]] is the third document in this set, and it sits on top of the other two rather than beside them: the efficiency plan supplies the models (strong planner, small executor) and the harness hygiene (think: false, prefix caching, compaction); the tool-RAG plan supplies each step's pinned tool subset. Work it after the tool-RAG eval harness and progressive disclosure (priority items 1–2 above) — sequencing is only measurable once retrieval is in place — and before committing to the Qwen3.6 model swap on real numbers (item 3), since the planner/executor split decides which models actually matter.

## What neither plan fixes

Both research passes optimise inference — how fast and how smart the model runs. Neither touches the code problems already found in testing: the planner timing out at 111 seconds, and the executor giving the model zero tools and then failing it for not calling one. No inference speed, engine swap, or retrieval trick fixes those. They are PockPock bugs, and they have to be fixed in PockPock.