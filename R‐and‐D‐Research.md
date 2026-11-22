# R&D Research

This is the index for PockPock Agent's research-and-development work: deep research into running local AI efficiently on a consumer PC, into making a local agent pick the right tool without burning its whole context window on tool schemas, and into sequencing work so a small local model can execute it — a strong planner breaks a task into small sequential subtasks with checkable done-conditions, and the small model runs one step at a time.

Hardware in scope throughout: **NVIDIA RTX 4070 12 GB VRAM, AMD Ryzen 7, 32 GB RAM, Windows with WSL2** (the reference PC used for validation is an RTX 4070 SUPER 12 GB). App in scope: PockPock Agent — Python FastAPI backend, Electron UI, local Ollama models, OpenClaw / NemoClaw agent modes, MCP servers, 40+ tools.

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

Since then: PR #94 (plan-and-sequence) and PR #95 (agentic Phase 1: eval harness, skill memory, verifier) are merged and released in 0.2.4; the executor zero-tools bug (#92) is fixed in 0.2.5. **Validated live on 2026-11-21**, and the bugs found are fixed in PR #108 (including the planner timeout): see [[R&D Research|R-and-D-Research]] → Validation.

## Validation — 2026-11-21

Every feature on these pages was checked on the reference PC (**RTX 4070 SUPER 12 GB**, Windows) with the
real `qwen3.5:9b`, through a gateway and planner started from source, plus the unit tests and both evals.
Bugs that only showed up live were fixed in PR [#108](https://github.com/PockPock9/PockPockAgent/pull/108).

| Feature | In place | How it was checked | Result |
|---|---|---|---|
| `think: false` for Qwen 3.5 | Yes | Live chat with qwen3.5:9b; then tool-call turns measured directly | Chat: non-empty reply in 6 s ✅. **Bug fixed (round 2):** tool-call turns go through Ollama's `/v1`, which **ignores `think: false`**, so every agent tool step thought first (a 9B tool call 4.6 s / 250 tokens vs 1.5 s / 83). Now also sends `reasoning_effort: "none"`; mean time to the tool call 1.50 → 0.61 s ✅ |
| Simple-task routing, router default `qwen3.5:2b` | Yes | Live, with the router model **not installed** on this PC | **Bug fixed:** the fallback picked an embedding model (every chat failed first, ~20 s lost) or loaded the unloaded 27B. Now: chat models only, loaded model first; 1.5–3.8 s ✅ |
| keep_alive 30m, `num_ctx` 16K | Yes | Ollama logs during a full agent task | **Bug fixed:** the same model loaded 2–3 times per task (8K planner, 32K tool calls — Ollama's `/v1` tool path ignores `num_ctx`). Now one load per task ✅ |
| Tool-RAG retrieval (keyword) | Yes | `evaluate_tool_retrieval.py` | Recall@5 0.992, schema tokens −36% (matches PR #93) ✅ |
| Tool-RAG dense path | Yes | Installed `nomic-embed-text-v2-moe`, eval `--embed` | **First measurement:** Recall@5 **1.000**; latency ~195 ms/query (above the 50 ms target) ✅ |
| `search_tools` hydration | Yes | Live agent run | Called by the model in a real run ✅ (first live use) |
| Context compaction (75% of 32K) | Yes | Live: an agent task reading ten 11.7 KB files (~29K tokens) from an open folder; a 122K-character chat | **3 bugs fixed:** the plan gave no read tool for "read the files in this folder"; pruned results became a bare stub and the model **invented 2 of 10 values**; reading back the saved file failed and stopped the run. After the fixes compaction triggered every run (~32K → ~12.6K tokens) and **4 of 4 runs were 10/10 correct**. Chat compaction kept a first-message fact ✅ |
| Planner timeout (~111 s) | — | Code reading + tests | **Fixed:** planner calls stream; 240 s silence / 600 s per call (900 s large) |
| Plan review (critic) | Yes | Live | **Bug fixed:** a loosely written verdict or revision failed the whole plan (502). Now shown unreviewed/unrevised with findings |
| Full agent run | Yes | Live, approvals pressed like a user | 3 of the last 4 runs passed (12–31 s); the failure (a "read it back" check with no read tool) is fixed |
| Plan-and-sequence | Yes | Live through `/api/agents/plan-sequence` + `run-sequence` | **4 bugs fixed** (5-step minimum, wrong artifact tool, task-folder checks, no read-then-write). Then **3 of 3 runs completed**, 12–16 s |
| Agent eval harness | Yes | `run_agent_eval.py` | Stub executor 19/19. **First real-model run:** qwen3.5:9b pass@1 **0.895** (17 of 19, ~9 s and ~4,800 tokens per task); the 2 misses left values out of a summary and a budget (model quality, not harness bugs) |
| Skill memory | Yes (off by default) | Unit tests | Behind `POCKPOCK_SKILLS_ENABLED` |
| External verifier service (:8775) | Standalone | Code reading | Started only by `pockpock.py`; the desktop app and gateway do not use it yet |
| Qwen3.6-35B-A3B (priority item 3) | Ollama `qwen3.6:35b-a3b` (22 GB) | Measured through Ollama + live PockPock runs | 61% CPU / 39% GPU; decode **66.5 tok/s**, 9/9 tool calls. **Bug fixed:** `qwen3.6` was not recognised as a thinking model (empty chat replies). Works in PockPock, but a 10-file agent task took **326 s vs 34 s** on the 9B: fine for chat, too slow as the default agent model on this PC |
| MTP speculative decoding (item 4) | Built into Ollama's Qwen3.6 | A/B with `draft_num_predict` 2 vs 0, same weights | **+38% decode** (48.3 → 66.5 tok/s), tool calls 9/9 both ways; output not bit-exact between on and off ✅ |
| FreeToken / llama-server `--n-cpu-moe` (item 4) | Scripts only | — | **Not run:** both need WSL2 changes (28 GB cap, `wsl --shutdown` stopping Docker and NemoClaw, CUDA 13), and the app cannot use FreeToken today |

**Still open:** FreeToken and llama-server `--n-cpu-moe` (need WSL2 changes), and the verifier service
wired into real runs. Results of the second round (compaction, Qwen3.6, MTP) are in
`docs/experiments/README.md` and PR [#108](https://github.com/PockPock9/PockPockAgent/pull/108). The live checks
are a few small tasks per path — working paths, not success-rate measurements.

## Source reports

- Local AI efficiency, Part 1 — read 2026-11-17. Ollama = llama.cpp, MoE offloading, quantisation knee, model picks.
- Local AI efficiency, Part 2 — read 2026-11-17. What is new in 2026 beyond Part 1: Qwen3.6-35B-A3B, FreeToken, MTP / DFlash2, the FP4-on-Ada trap, agent-loop hygiene.
- RAG for tool calling — read 2026-11-18. Tool retrieval, progressive disclosure, hybrid retrieval, ToolScope, TinyAgent, sqlite-vec, eval harness.
- Plan-and-sequence design — written 2026-11-17, from Kan's idea. A design, not a research pass: planner/executor split, subtask schema with typed done-conditions, code-first verifier, state capsule, gated build sequence. Token figures were design targets at writing time; P1 has since measured them (max step prompt 390 tokens, capsule max 109) and PR #94 is merged.

## Where plan-and-sequence fits

[[Plan-and-Sequence|Plan-and-Sequence]] is the third document in this set, and it sits on top of the other two rather than beside them: the efficiency plan supplies the models (strong planner, small executor) and the harness hygiene (think: false, prefix caching, compaction); the tool-RAG plan supplies each step's pinned tool subset. Work it after the tool-RAG eval harness and progressive disclosure (priority items 1–2 above) — sequencing is only measurable once retrieval is in place — and before committing to the Qwen3.6 model swap on real numbers (item 3), since the planner/executor split decides which models actually matter.

## What neither plan fixes

Both research passes optimise inference — how fast and how smart the model runs. Neither touches the code problems already found in testing: the planner timing out at 111 seconds, and the executor giving the model zero tools and then failing it for not calling one. No inference speed, engine swap, or retrieval trick fixes those. They are PockPock bugs, and they have to be fixed in PockPock.

**Update 2026-11-21:** both bugs are now fixed in PockPock itself — the executor zero-tools bug in 0.2.5 (#92), and the planner timeout in PR #108 (planner calls stream, so a slow model is no longer cut off at ~111 s).