# Critical Review

An honest review of the two research plans — [[Local AI Efficiency|Local-AI-Efficiency]] and [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]] — read together, with the combined priority order. The reviews below are the Critical review sections from the two plan artifacts, carried over in full.

## Review of the local-AI efficiency plan

My honest assessment after reading both research passes together: **trust the techniques, don't trust the exact speeds until they're measured on this PC.** The core of the plan is solid and well-sourced — but a lot of the numbers sitting on top of it are softer than they look, and neither pass fixes the bugs that are actually breaking PockPock today.

### What's solid

These four findings hold up — they're grounded in how the software actually works, not in a single benchmark run:

- **Ollama is llama.cpp.** Since May 2026 there's no faster general engine hiding underneath to switch to — the win is in configuration, not migration.
- **MoE offloading with `--n-cpu-moe` is the big lever.** Keeping experts in RAM instead of letting Windows silently page an oversize CUDA allocation is the difference between a usable 30B-class model and a 5× slowdown with no error message.
- **Q4 is the quantisation knee.** Quality loss stays nearly flat down to Q4_K_M, then roughly quadruples at Q3 and falls off a cliff at Q2 — especially risky for tool-call JSON.
- **The FP4-on-Ada warning matters.** The RTX 4070 has no FP4 datapath; chasing NVFP4 checkpoints on this card can be slower than FP8, not faster.

### What's shaky

Most tokens/sec figures in this plan are **community measurements or vendor claims, not benchmarks on this actual RTX 4070 machine** — different card, different RAM, different context, different build. Treat them as directional, not as promises:

- **FreeToken and Strata look exciting but are unproven** — Linux-only, brand new, and resting on single-source numbers. Worth a test lane in WSL2, not a foundation to build the plan on.
- **The Qwen3.6 pick leans on the vendor's own benchmarks.** The +27% Terminal-Bench and +37% MCPMark gains are Alibaba's model-card figures; the speed parity on a 4070 is one community measurement.
- **Single-rig results generalise poorly.** MTP gains, expert-cache multiples and WSL2 overheads in this document were each measured once, on someone else's hardware.

Rule: a number isn't real for this machine until llama-bench says so here.

### The shared blind spot: this plan doesn't fix PockPock's own bugs

Both research passes optimise inference — how fast and how smart the model runs. Neither touches the code problems already found in testing: **the planner timing out at 111 seconds**, and **the executor giving the model zero tools and then failing it for not calling one**. No inference speed, engine swap, or retrieval trick fixes those. They are PockPock bugs, and they have to be fixed in PockPock.

**Update 2026-11-21:** both bugs are now fixed in PockPock itself — the executor zero-tools bug in 0.2.5 (#92), and the planner timeout in PR #108 (planner calls stream, so a slow model is no longer cut off at ~111 s).

## Review of the tool-RAG plan

The stronger of the two plans — with its limits stated plainly.

### Verdict

This is the **stronger of the two research plans**. Its evidence is better and its design is more concrete. The two plans are **complementary, not competing**: efficiency makes the model faster, tool-RAG makes it smarter per token spent.

### Why the evidence holds up better

- **Grounded in studies, not just vendor claims** — peer-reviewed studies: ToolRet, ToolScope, TinyAgent and others with reproducible numbers, not marketing pages.
- **Anthropic's own measurements** — Tool Search cutting schema tokens 77,000 → 8,700 (−85%) while selection accuracy rose.
- **A small-model result that matters for PockPock** — a 1.1B model with retrieval beat GPT-4-Turbo on tool tasks (80.06% vs 79.08%), which is exactly the bet a local-model app needs to be true.

### Why the design is concrete

Not a direction — a buildable shape:

- **Hybrid retrieval** (BM25 + dense), not dense-only.
- **Top 5–8 tools** per turn, with full schemas only for those.
- **Eval harness first**, before any retriever is tuned.
- **Gated phases with real targets** — Recall@5, schema-token reduction, and latency gates that have to be met before moving on.

### Honest caveats — read these with the numbers

Three limits qualify the headline gains, and none of them should be dropped when this plan is quoted:

- **Anthropic's numbers come through secondary summaries.** The primary Anthropic page was not fetched in full during the research, so treat the Tool Search figures as a vendor measurement reported second-hand.
- **Retrieval at large scale is genuinely hard.** The best retriever scores only ~34% (33.83 nDCG@10) on a 43,000-tool benchmark. Retrieval is not a solved problem — it is a measured one.
- **Synthetic evals inflate gains about 10× over real user phrasing** — +32pp on AI-written tests vs +3pp on real requests in the practitioner eval cited in this plan.

At PockPock's ~40 tools those caveats matter less — recall is far easier at this scale than at 43k tools — **but the eval must use real requests, not made-up ones.** That condition is not optional; it is what keeps the Phase 0 harness honest.

### The shared blind spot — this plan does not fix PockPock's own bugs

Planner timing out at 111 seconds and the executor giving the model zero tools are code bugs in PockPock itself.

No retrieval improvement fixes those. A perfect retriever still fails if the planner never returns in time, or if the executor hands the model an empty tool list.

Both research plans share this blind spot — they improve the model and the context around it, not the broken code paths underneath.

**Update 2026-11-21:** both bugs are now fixed in PockPock itself — the executor zero-tools bug in 0.2.5 (#92), and the planner timeout in PR #108 (planner calls stream, so a slow model is no longer cut off at ~111 s).

## Combined priority order — both plans together

If both plans are worked as one programme, this is the order to do them in:

1. **The `think: false` fix — cheapest win first.** Turn thinking off for tool calls and JSON. Already filed as issue #86. Smallest change, immediate payoff, and it unblocks honest measurement of everything after it.
2. **Tool-RAG's eval harness and progressive disclosure.** Build the Phase 0 harness on real requests, then ship progressive disclosure with hybrid retrieval to the top 5–8 tools. This is the core of the tool-RAG plan and the highest-leverage structural change.
3. **Test Qwen3.6 on your PC for real numbers.** From the efficiency plan: stop trusting community and vendor tokens/sec figures and measure Qwen3.6 on the actual RTX 4070 + Ryzen 7 machine. Real numbers decide whether it earns a place in the stack.
4. **FreeToken and MTP — experiments only, not the plan.** Both are promising and both are unproven at this scale. Try them, measure them, but do not build the plan on them.

## Implementation update (2026-11-18)

PR #93 implements the `think: false` fix (priority item 1) and Tool-RAG Phases 1–4 (priority item 2) — see [[Local AI Efficiency|Local-AI-Efficiency]] and [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]] for the measured results. It is **merged** (2026-11-17, squash merge; main head `2a0c210`). The shared blind spot still stands: the planner 111-second timeout and the executor zero-tools bug were explicitly out of scope for that implementation and remain unfixed. Priority items 3 (measure Qwen3.6 on the real PC) and 4 (FreeToken / MTP as experiments) are still open.

Since then: PR #94 (plan-and-sequence) and PR #95 (agentic Phase 1: eval harness, skill memory, verifier) are merged and released in 0.2.4; the executor zero-tools bug (#92) is fixed in 0.2.5. **Validated live on 2026-11-21**, and the bugs found are fixed in PR #108 (including the planner timeout): see [[R&D Research|R-and-D-Research]] → Validation.