# Tool-RAG for Tool Calling

RAG (retrieval-augmented generation) applied to tool calling for PockPock Agent: how to make a local agent use tools effectively without depending heavily on the model's reasoning. Read 2026-11-18, via web index; no live-browser verification of vendor pages was performed in that session.

Scope: Python FastAPI backend, Electron UI, local Ollama models (Qwen3/Qwen3.5), OpenClaw/NemoClaw modes, MCP servers, 40+ tools.

Evidence tiers: ✅ **Benchmark / peer-reviewed** = published benchmark or paper with reproducible numbers · 🏭 **Vendor** = vendor's own blog/docs, single-example measurements · 👥 **Community / practitioner** = repos, blogs, evals by individuals — directionally useful, not proof. Anything unlabelled is synthesis of the labelled evidence.

## The problem, measured

Each MCP tool costs 550–1,400 tokens of schema; three MCP servers (GitHub/Slack/Sentry) consumed 143,000 of a 200,000-token window — 72% — before any user message (👥 Apideck/Perplexity, widely quoted; treat the 72% as one team's report, not a universal constant). Microsoft Research ("Tool-space interference in the MCP era", Sep 2025, 🏭/research blog) finds large tool spaces can lower performance **by up to 85% for some models**; OpenAI's guidance is a hard limit of 128 tools and "aim for fewer than 20 at a time". Anthropic reports tool-selection accuracy degrades past **30–50 tools** in context. PockPock's 40+ tools sit right in the degradation zone.

## Ranked moves

1. **Do progressive disclosure + hybrid tool retrieval first — the highest-leverage change.** Anthropic's own measurements (🏭 vendor): Tool Search cuts MCP schema tokens 77,000 → 8,700 (−85%) and *raises* tool-selection accuracy (Opus 4: 49% → 74%; Opus 4.5: 79.5% → 88.1%). The mechanism is general, not Claude-specific: never put 40 full schemas in context; always load a 1-line index (~15–30 tok/tool), retrieve top 5–8, hydrate full schemas only for those.
2. **Fix the tool surface before the retriever.** ToolScope (✅ ACL 2026) shows merging overlapping tools + context-aware filtering lifts GPT-4o tool selection on Seal-Tools from ~55% (BM25/dense retrieval alone) to 87.5% CSR@5 — and merging alone (removing only 2.1% of tools) took 69.4% → 91.2%. Overlapping names/descriptions are the dominant failure below ~50 tools (Microsoft Research).
3. **Use hybrid retrieval (BM25 + dense), not dense-only.** On ToolRet, dense-only is weak; a community hybrid mix beat both single methods on every setting (👥). BM25 alone beats ColBERTv2 on ToolRet (✅). Hybrid is the safe default.
4. **Two-stage retrieval is the accuracy-per-token winner for small models:** coarse hybrid recall (top 20–30) → cheap rerank/classifier → top 5–8 full schemas to the LLM. TinyAgent (✅ EMNLP 2024) is the cleanest proof for small models: a fine-tuned DeBERTa-v3-small classifier + example retrieval got tool recall 0.998, halved prompt tokens (2,762 → 1,397), and *beat* both no-RAG and naive-RAG accuracy — with a 1.1B model beating GPT-4-Turbo (80.06% vs 79.08%).
5. **Retrieval is genuinely hard — set expectations accordingly.** ToolRet (✅ ACL 2025): the best off-the-shelf retriever scores only 33.83 nDCG@10 over 43k tools; swapping oracle toolsets for retrieved ones costs ~10–11 points of end-task pass rate. At 40 tools (not 43k) recall will be far better than ToolRet's, but you must measure it on *your* tools with *real* user phrasing — synthetic evals inflate gains ~10× (👥 mcp-tool-rag: +32pp synthetic vs +3pp real).
6. **For the index, embed rich per-tool documents and freeze the embedder.** Embed name + description + parameter names/descriptions + 3–5 example requests + error cases + past successful uses, as *separate* retrievable docs per tool. Local default: `nomic-embed-text-v2-moe` via Ollama (already in the stack, 768-dim, 8k ctx) or `bge-small-en-v1.5` (33M, CPU-fast). Store: **sqlite-vec now** (40 tools = brute force is milliseconds), **LanceDB** if you scale past ~10k docs or need native hybrid search.
7. **Don't fine-tune first; constrain and correct first.** Fine-tuning is the strongest lever in the literature (1.1B model 12.7% → 78.9% after LoRA; OPT-350M 77.55% ToolBench pass) but it is toolset-specific and a maintenance burden. Cheaper wins first: Ollama `format` JSON-Schema grammar for *argument* validation (note: it conflicts with `tools` — see below), schema validation + retry with the *actual error message* as feedback (only grounded feedback helps; ungrounded self-correction hurts), and deterministic routing for high-frequency intents.

## State of the art: tool retrieval benchmarks

**ToolRet — the reference benchmark for retrieval itself (✅ ACL 2025, Shi et al., arXiv:2503.01763).** 7,615 retrieval tasks over a 43,000-tool corpus (Web API / code function / customised app), avg 2.17 target tools per query, query↔target ROUGE-L only 0.06 (i.e. lexical overlap is near-zero — this is why keyword search alone fails).

| Retriever | nDCG@10 (no instruction) | nDCG@10 (with instruction) |
|---|---|---|
| NV-Embed-v1 (7B, best) | **33.83** | **42.71** |
| E5-Mistral-7B | 24.46 | 38.97 |
| BM25 | 18.72 | — |
| ColBERTv2 | 19.82 | — |

Every retriever: Recall@10 < 52%, Completeness@10 (all target tools in top-10) < 35%. Downstream cost is direct: on ToolBench-G1 with GPT-3.5, oracle toolset pass rate 62.0% vs 50.6% with bge-large-retrieved tools (**−11.4pp**); overall oracle 64.2 → −10.1pp. The fix in the same paper: **TOOLRET-train** (200k instruction-tuned instances) improves retrieval and lifts end-to-end tool-use pass rates by **10–20%**. Implication: generic embeddings are *bad* at tool retrieval out of the box; tool-specific training data or well-written descriptions + hybrid search are required. At 40 tools absolute recall will be much higher than ToolRet's (43k-tool corpus), but the *ranking* of methods transfers.

**Other benchmarks (✅):**

- **ToolBench / ToolLLM** (Qin et al. 2023): 16,464 real REST APIs, 49 categories, 126,486 instruction instances, 469,585 real API calls; ToolEval = ChatGPT judge. Approx pass rates: GPT-4 DFSDT ~0.70, ChatGPT DFSDT ~0.65, ToolLLaMA DFSDT ~0.55. Caveat: reproduced pass rates decay up to 40% over time as live APIs churn (StableToolBench).
- **BFCL** (Berkeley, ICML 2025; now **v4**, Jul 2025): the standard for *model* function-calling correctness (AST + state-based, 5,088 scoring cases). V4 weighting: Agentic 40%, Multi-Turn 30%, Live 10%, Non-Live 10%, Irrelevance 10%. Top score ~77.5 (Claude Opus 4.5, secondary tracker). BFCL measures the model, not the retriever — use it to pick models, ToolRet to pick retrievers.
- **Seal-Tools** (Wu et al. 2024): 4,076 API-like tools, 14,076 query–call pairs, incl. 586 nested multi-tool instances; retriever-fed (DPR/BM25) setup. A fine-tuned LLaMA2-7B gained Tool F1 +45.92pp and Parameter F1 +47.59pp over base — but only 66.83% Parameter F1 on unseen nested calls.
- **UltraTool**: 2,032 tools, 1,000 complex multi-tool tasks; used by ToolReAGt and ToolScope.

**Hierarchical taxonomies / registries:** the literature converges on *categorised* tool indexes rather than flat lists — category-first routing (langgraph-bigtool's `Literal` category retriever; ToolScope's context-aware filtering by category). No benchmark proves a taxonomy beats flat hybrid retrieval on its own; the proven wins are (a) merging duplicates, (b) hybrid search, (c) reranking. Graph approaches help specifically when tools have dependencies.

## Architectures that work

| Architecture | What it is | Measured evidence | Accuracy / token verdict |
|---|---|---|---|
| **Retrieve-then-plan (hybrid, top 5–8)** | Embed query → BM25+dense → inject only top-k schemas | mcp-tool-rag (👥): 92% top-5 on real requests vs 80% keyword / 89% dense; ToolRet mix NDCG@10 29.7 vs 27.9 keyword / 25.1 dense | Best default. ~85–90% token saving vs full schemas |
| **Two-stage: coarse → fine rerank** | Hybrid top 20–30 → LLM/classifier rerank → top 5 | TinyAgent (✅): classifier stage recall 0.998, prompt 2,762→1,397 tok, accuracy *up* vs no-RAG. Graph RAG-Tool Fusion rerank: +7pp / +14pp mAP@10 | **Best accuracy per token for small models** — recommended |
| **Tool search as a tool (`search_tools`)** | Model starts with 1 bootstrap tool, calls it to discover tools on demand | Anthropic Tool Search (🏭): 77k→8.7k tok, accuracy *up* (Opus 4 49→74%). Haystack `SearchableToolset` (BM25, threshold 8, top_k 3), langgraph-bigtool `retrieve_tools` | Best when the model is strong enough to know *when* to search; risky for weak models that never search — combine with upfront retrieval |
| **Progressive disclosure / lazy loading** | 1-line index always in context; full schema / docs / examples only on demand | Anthropic Agent Skills (🏭): ~100 tok/skill metadata, SKILL.md <5k tok on trigger. Anthropic Code Execution with MCP (🏭): 150k→2k tok (−98.7%) on one Drive→Salesforce workflow | Highest token saving; the 98.7% is a single vendor example, not a general guarantee |
| **Retrieved few-shot examples per tool** | Attach 1–3 successful call examples to each retrieved tool | TinyAgent (✅): examples restricted to classifier-selected tools were part of the winning recipe. mcp-tool-rag (👥): examples +3pp on *real* requests, +32pp on *AI-written* tests — the +32 is eval inflation, the +3 is the honest number | Worth it, but generate examples from real traces, never from the same LLM that writes your tests |
| **Graph RAG-Tool Fusion** | Vector retrieval → traverse tool-dependency graph → pull in prerequisites | ✅ arXiv:2502.07223: +71.7pp mAP@10 on ToolLinkOS (573 fictional tools, 6.3 deps avg), +22.1pp on ToolSandbox | Only worth it if your tools chain (output of A feeds B); overkill for 40 mostly-independent tools — but model the dependency edges now, cheaply |
| **Online-Optimised RAG (ORAG)** | Lightweight online gradient updates to tool embeddings from live task-success feedback | ✅ Sep 2025 paper: consistently beats dense baselines on UltraTool/FiQA/ToolRet splits, negligible latency, no LLM change | Phase-2 idea: log successes, then learn from them |

**Which gives the best accuracy per token, especially for small models?** Two-stage retrieval with a cheap classifier/reranker in front of the LLM (TinyAgent is the direct small-model proof: a 1.1B model with ToolRAG beat GPT-4-Turbo). Pure `search_tools`-as-a-tool delegates the retrieval decision to the model itself — that is exactly the reasoning you are trying to *remove* from a weak model, so for 2B–9B models prefer **deterministic upfront retrieval** (harness retrieves before the LLM call) with `search_tools` kept only as an escape hatch. Anthropic's accuracy *gains* from tool search were measured on Opus-class models; do not assume they transfer to Qwen3-4B.

## Building the tool index

**What to embed (per tool, as multiple documents — retrieval works better on short, focused docs than one giant blob):**

1. **Identity doc:** `name + one-line description + category/tags` — this is what the coarse stage matches.
2. **Capability doc:** full description + parameter names/descriptions + return shape + when *not* to use it (negatives matter: ToolRet's low query↔target overlap means the description must contain the user's words, not just API jargon).
3. **Example docs (2–5 per tool):** real user phrasing → correct call with arguments. Highest-value content; also the source of the +3pp real-world gain above. Harvest from your own traces, not LLM generation.
4. **Failure doc:** common errors, wrong-tool confusions (e.g. `search_files` vs `grep_files`), and the fix. Feeds the self-correction loop.
5. **Usage doc (learned):** past successful uses — query text that previously led to this tool. This is what ORAG learns automatically; you can start with a static version.
6. **Metadata (filter, don't embed):** risk level (read vs write vs destructive), required permissions, MCP server, cost/latency. Filter *before* ranking (mcp-tool-rag: permission-unaware search shows a forbidden tool on 63–88% of requests; filtering after ranking costs accuracy).

**Embedding models — local and cheap (⚠️ MTEB scores ≠ tool-retrieval scores; ToolRet shows MTEB rank order only weakly transfers, Spearman 0.441):**

| Model | Params / dims / ctx | MTEB English retrieval v2* | Ollama? | Notes |
|---|---|---|---|
| bge-small-en-v1.5 | 33M / 384 / 512 | 53.86 | ✅ `bge-small` | Fastest CPU option; only 0.89pp behind bge-base |
| bge-base-en-v1.5 | 109M / 768 / 512 | 54.75 | ✅ | Balanced default if not using Ollama embed |
| nomic-embed-text-v1.5 | 137M / 768 / 8,192 | 47.97 | ✅ | Long ctx, matryoshka truncation; older overall-MTEB ~62 |
| nomic-embed-text-v2-moe | ~957MB / 768 / 8,192 | — | ✅ `nomic-embed-text-v2-moe` | **Recommended default for this app** — already Ollama-served, multilingual, lightest DB in local tests |
| BGE-M3 | 568M / 1024 / 8,192 | — | ✅ `bge-m3` | Multilingual + multi-function; 1.2GB |
| qwen3-embedding 0.6B / 4B / 8B | 0.6–8B / 1024–4096 / up to 40k | top-tier | ✅ | Best quality, but 4B is ~2× latency and ~2.5–3× disk vs nomic in a local sqlite-vec test; use only if retrieval recall is the bottleneck |
| arctic-embed-m-v2.0 | 305M / 768 / 8,192 | 58.41 | — | Best small-model MTEB retrieval (Oct 2026); Apache-2.0; not in Ollama by default — needs sentence-transformers |

* Supermemory leaderboard snapshot, Oct 2026. **Freeze the embedder once chosen** — changing it forces a full re-index.

**Vector stores for a local desktop app:**

| Store | Fit for this app |
|---|---|
| **sqlite-vec** | **Recommended now.** SQLite extension, zero server, works everywhere Python+SQLite runs. Brute-force only (no ANN in released version) — irrelevant at 40 tools / a few hundred docs (sub-ms). Pre-1.0, expect breaking changes; pin version. |
| **LanceDB** | **Recommended when you scale.** Truly embedded, disk-backed, IVF-PQ/HNSW ANN, native BM25 + vector hybrid search + reranking in-process, Apache-2.0, `pip install lancedb`. Best embedded pick in 2026 tier lists; sub-10ms at 1M vectors. |
| Chroma | Friendly DX, but HNSW must fit in RAM (~4.8GB per 1M×768-dim) and Windows PersistentClient crash reports; Chroma Cloud shuts down Dec 2026 (writes Dec 7, reads Dec 22) — OSS continues, but the ecosystem signal is negative. Avoid for new work. |
| Qdrant local mode / Milvus Lite | Dev harnesses for their servers, not durable embedded stores; fall back to exhaustive search. Avoid. |
| Plain NumPy / in-memory brute force | Honestly fine at 40 tools — a 40×768 float32 matrix is 123KB. Don't over-engineer; add sqlite-vec when you want persistence + metadata filtering. |

## Evidence on small models (2B–9B)

**Yes — small models can use tools well when tools are retrieved for them, and the effect is large. The strongest evidence is fine-tuning + retrieval combined, but retrieval alone also helps:**

- **TinyAgent (✅):** after LoRA fine-tuning, 1.1B: 12.71% → 78.89%; 7B: 41.25% → 83.09% (GPT-4-Turbo: 79.08%). With ToolRAG: 80.06% / 84.95% — *above* GPT-4-Turbo, at 2.9s end-to-end on a MacBook Pro M3 (1.1B, 4-bit). This is the single most relevant paper for this app.
- **TinyLLM (✅, arXiv:2511.22138):** BFCL overall — xLAM-2-3b-fc-r **65.74%** (81.03% live, 88.22% non-live AST, 55.62% multi-turn) with hybrid SFT+PEFT+RL+DPO; Qwen3-4B (prompted) 62.04%. 1–3B models >> <1B models. Multi-turn is the weak spot everywhere (55% vs 88% single-turn).
- **OPT-350M SFT (✅, AAAI 2026):** single-epoch SFT → **77.55% ToolBench pass**, vs ToolLLaMA-DFS 7B 30.18% and ChatGPT-CoT 26%. ⚠️ Caveat: ToolEval is a ChatGPT judge, the model was optimised specifically for ToolBench, and generalisation is unverified — treat as "specialisation beats scale on a narrow toolset", not "350M beats GPT-4 generally".
- **Community local bench (👥, Mac Mini M4, 50 tests/category):** BFCL — Bonsai-8B (1-bit) 73.3%, Gemma 4 E4B 65.3%, Qwen3.5-9B 61–64%, Qwen2.5-7B 63.3%. But on NexusRaven (real API semantics) Qwen3.5-9B scored 75% vs Bonsai-8B 43.8% — **BFCL measures format compliance; semantic understanding is a different axis.** BFCL v4 (secondary source): Qwen3-8B 42.6, Qwen3-4B 35.7, Qwen3-1.7B 28.4; maker-reported Qwen3.5-9B BFCL-V4 66.1 (🏭 vendor claim).
- **Warning — benchmarks don't predict large-toolset behaviour (👥):** one real MCP server eval found Qwen2.5/Llama-3.1 7–8B scoring **5–7% tool-selection accuracy against a 69–70-tool schema**, despite good public benchmark scores at small tool counts. Always eval on *your* schema.
- **NVIDIA position paper (🏭/opinion, arXiv:2506.02153):** estimates 40–70% of agent model calls could be handled by specialised small models, 10–30× cheaper/faster. These are the authors' *estimates*, not measurements.

**Token savings, measured:** TinyAgent ToolRAG 2,762 → 1,397 prompt tokens (−49%) with accuracy *up*; Anthropic Tool Search −85% tokens with accuracy *up* (Opus-class); a practitioner RAG-MCP eval (👥, n=150 tasks) reported 58% → 81% task completion and 44k → 23k avg prompt tokens (−48%). Expect roughly **50–85% schema-token savings** at 40 tools, with accuracy flat-to-better *if* retrieval recall is high (≥95% top-5).

## Related techniques that reduce dependence on model reasoning

| Technique | How it compares / combines with tool RAG | Evidence |
|---|---|---|
| **Deterministic routing (keyword/intent rules before the model)** | Complements RAG: route high-frequency, unambiguous intents (exact command names, UI actions, regex/keyword hits) straight to a tool or a pinned tool subset; RAG handles the long tail. Anthropic's own workflow taxonomy lists routing-by-algorithm alongside routing-by-LLM. | 👥 Practitioner claims: 50–80% of traffic routed without an LLM call; deterministic router p95 <8ms vs 600–1,200ms for an LLM router. No peer-reviewed benchmark — treat as experience, not measurement. Risk: rule rot as tools change; keep rules generated from the same registry as the index. |
| **Tool-use fine-tuning (SFT/LoRA/DPO)** | Strongest single lever in the literature, and *stacks* with RAG (TinyAgent: FT alone 78.89% → FT+ToolRAG 80.06%). But it bakes in *your* toolset: TinyAgent's own caveat is that adding new tools only works for GPT models because the open models were fine-tuned on the original 16 tools. | ✅ See §4 numbers. Cost: a weekend of LoRA per model (practitioner consensus); needs your own trace dataset. Defer until the retrieval layer is measured — fine-tuning on top of bad retrieval bakes in bad habits. |
| **Constrained decoding / grammar-based JSON** | Removes *format* failures, not *selection* failures. Ollama `format: <JSON Schema>` is genuine token-level masking (schema → llama.cpp GBNF grammar → GrammarSampler). **Critical gotcha for this app: `tools` and `format` are mutually exclusive in Ollama in practice** (non-empty `tools` + `format` → empty `tool_calls`, ollama#8095; `tool_choice` silently ignored). Native Ollama tool calling is *not* constrained — a post-hoc parser extracts calls from free text. Practical pattern: use `tools` for selection, then validate arguments with Pydantic/JSON-Schema in your harness and retry on failure; or use `format` with a discriminated-union schema in a *separate* argument-filling call (two-call pattern). llama.cpp `--json-schema` / `--grammar-file` gives the same guarantee if you bypass Ollama. | ✅ Mechanism verified against Ollama source/issues (research note, 2026-05). LM Studio warns models <7B may fail structured output even with constraints — test on your exact model. |
| **Self-correction loops on failure** | Combines well: retrieval gets the right tool in context; the loop fixes wrong *arguments*. Only works with **grounded, external feedback** (tool error message, schema validation failure, test result). | ✅ Reflexion: HumanEval 80% → 91% pass@1. Self-Refine: ~20% avg improvement. Huang et al. (ICLR 2024): intrinsic self-correction *without* external feedback consistently *degrades* accuracy. RAG-Repair (IBM, kubectl): RAG+reflection improved pass rate for 55% of models, +36% correct answers on average; troubleshooting docs beat official docs by +10pp. Cap at 2–3 retries; log every failure as a future training/example datum. Structured Reflection (2026): train Reflect→Call→Final; Repair@5 26.4% vs 0.7% baseline on Llama-3.1-8B — promising but low absolute numbers. |
| **Small classifier as router (TinyAgent-style)** | A fine-tuned DeBERTa-v3-small (or a frozen embedder + logistic regression on your traces) does multi-label tool classification *before* the LLM. This is deterministic-ish, fast, auditable, and the best-proven small-model pattern. | ✅ TinyAgent: recall 0.998 with avg 3.97 tools. Cheaper to train than LLM fine-tuning; retrainable when tools change. Recommended as the Phase-2 upgrade over pure embedding retrieval. |

**Combination order (cheapest → strongest):** deterministic routing + hybrid retrieval → schema validation + grounded retry → classifier reranker → LLM fine-tuning on your traces. Each step is independently measurable; don't stack them blind.

## Real implementations to learn from

- **LangChain / langgraph-bigtool** (https://github.com/langchain-ai/langgraph-bigtool): the cleanest reference implementation of the pattern — one `retrieve_tools` meta-tool, tools in a LangGraph store with embeddings, custom retriever hook (`retrieve_tools_function`). ⚠️ v0.0.3 (Jun 2025), no feature releases since; predates LangChain 1.0 `create_agent`/middleware; retrieval misses fail silently (agent answers without the tool). **Copy the pattern, not the package** — reimplement the ~150-line core in your FastAPI backend so you control fallback and logging.
- **LlamaIndex** (https://developers.llamaindex.ai/python/examples/agent/openai_agent_retrieval/): `ObjectIndex` over Tool objects + `tool_retriever` on the agent; the most mature "index arbitrary objects" abstraction. Useful if you already use LlamaIndex; otherwise overkill.
- **Haystack `SearchableToolset`** (https://docs.haystack.deepset.ai/docs/searchabletoolset): BM25 `search_tools`, threshold-based passthrough/search modes — the simplest production-shaped version, and a reminder that BM25 alone is a respectable baseline.
- **Claude Code / Anthropic** (🏭): Tool Search (deferred loading, auto-trigger >10% of context) + Agent Skills progressive disclosure + Code Execution with MCP. The *design* to copy: metadata-always / body-on-trigger / scripts-never-in-context. Note the failure mode discovered in Oct 2026 research: at 1,000 irrelevant skills, recall of the right skill fell 73.6% → 27.4% — progressive disclosure degrades too; retrieval quality is the ceiling.
- **OpenClaw / NemoClaw:** core OpenClaw registers *all* MCP tools at startup (the naive pattern — your current problem). Its community's answer is CLI + `TOOLS.md` progressive disclosure and `mcporter`. Lesson: the framework won't save you; the harness (your backend) must own retrieval. No evidence OpenClaw has a built-in tool-RAG layer.
- **AutoGPT-style agents:** historically the worst case — flat tool lists in prompt, no retrieval layer; useful only as a cautionary example.
- **Microsoft Magentic-One / Agent Framework** (✅ paper + framework): orchestrator + specialists with Task/Progress Ledgers; 38% GAIA, 32.8% WebArena, 27.7% AssistantBench. Relevant less for tool retrieval than for *planner/executor separation*: the orchestrator plans against a small tool surface per specialist. If you adopt OpenClaw "agent modes", give each mode its own pinned tool subset — that is Magentic-One's insight applied cheaply.
- **Open-source tool-RAG implementations worth copying:** `langgraph-bigtool` (pattern reference); **mcp-tool-rag** (https://glama.ai/mcp/servers/rafae-gill/mcp-tool-rag/tree — permission-first hybrid retrieval, honest eval, *not production-hardened*); **graph-tool-call** (https://glama.ai/mcp/servers/SonAIengine/graph-tool-call — hybrid BM25+graph+embedding, `search_tools`/`get_tool_schema` MCP gateway; vendor-style claims of "12% → 82% accuracy, 79% fewer tokens" are the author's own regression suite, not an independent benchmark); **ToolRAG** (https://github.com/antl3x/ToolRAG) and **MCP-Zero** (https://github.com/xfey/MCP-Zero) — listed in agent-harness surveys, not independently evaluated here. **ToolGen** (ICLR 2025, https://github.com/Reason-Wang/ToolGen) is the research frontier: retrieval + invocation in one generative step over 47k+ tools — interesting, not yet a drop-in.

## Practical design for this app

**Recommended architecture (build in this order):**

```
User request
  │  ① Deterministic router (keyword/regex/intent rules from registry; high-confidence only)
  │     └─ hit → pinned tool(s), skip to executor
  │  ② Hybrid retrieval (BM25 + dense over tool docs) → top 20–30
  │  ③ Rerank: cross-encoder or tiny classifier (or LLM-judge only if model is strong)
  │     └─ top 5–8 tools (+ always-on core tools: e.g. search/read/exec — max ~10 in context)
  │  ④ Planner LLM (Qwen3/Qwen3.5 via Ollama) sees ONLY those schemas + 1–3 examples each
  │  ⑤ Executor: validate args (Pydantic/JSON Schema) → run → on error, feed error back,
  │     retry ≤2×; on repeated failure or "no suitable tool" signal → ⑥
  │  ⑥ Fallback: widen retrieval (top 15, looser threshold, category browse via search_tools),
  │     then escalate to user / larger model if configured
  │  ⑦ Log every (query, retrieved, chosen, success/failure) → nightly: new examples,
  │     description fixes, classifier retraining data
```

**Index build (offline, on tool-registry change):**

- Source of truth: a tool registry (one YAML/JSON per tool: name, category, description, params, examples, errors, risk, MCP server). The registry *generates* both the runtime tool list and the index — never hand-maintain two copies.
- Emit 3–5 docs per tool (identity / capability / examples / failures), embed with a **frozen** `nomic-embed-text-v2-moe` via Ollama `/api/embed`, store in **sqlite-vec** (plus a BM25 index — `rank-bm25` or SQLite FTS5 — in the same DB file). Rebuild is seconds at this scale; version the index by `(embedder model, registry hash)`.
- Add dependency edges now (tool A output → tool B input) as registry metadata; you don't need graph traversal on day one, but Graph RAG-Tool Fusion shows it's the biggest win when tools chain.

**Where it plugs in:** a `ToolRetriever` service in the FastAPI backend, called by the planner *before* each Ollama chat call (not by the model). The model also gets a `search_tools` escape-hatch tool for mid-task discovery. Per-mode tool subsets (OpenClaw modes) are a *filter* applied before retrieval, not a separate index.

**Fallback when retrieval misses:** (a) widen k and lower the similarity threshold; (b) category browse — expose `list_tools_by_category` so the model can enumerate a category; (c) if the model's response indicates no suitable tool, re-retrieve with a model-rewritten query (ToolReAGt's iterative refinement, +8.9% retrieval accuracy); (d) log the miss — a miss the user corrects is your best training datum. Never silently answer without tools when the task needed one; surface "I couldn't find a tool for X" explicitly.

**How to measure success (build the eval harness before the retrieval layer):**

- **Tool-selection accuracy:** Recall@5 / Recall@10 on a held-out set of *real* user requests (≥100, written by humans, not by the LLM that writes your examples). Target: Recall@5 ≥ 95% at 40 tools (achievable — mcp-tool-rag hit 92% on a harder set; TinyAgent 99.8% with a classifier).
- **Tokens per task:** schema tokens in context per turn; target −50–80% vs full-schema baseline.
- **Task success rate:** end-to-end pass on a fixed task suite (your own τ-bench-style set); track separately from retrieval recall — ToolRet shows they diverge by ~10pp.
- **Latency:** retrieval should be <50ms (in-process); measure it.
- **Failure taxonomy:** log every miss as retrieval-miss / wrong-selection / bad-arguments / execution-error so you know which layer to fix.

**Risks and failure modes:**

| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| Retrieval misses the right tool (silent) | High; the #1 failure mode in all papers | Widen-and-retry fallback; `search_tools` escape hatch; Recall@5 eval gate on every registry change |
| Stale index (tool added/changed, index not rebuilt) | High in a desktop app with user-added MCP servers | Registry-hash versioning; rebuild on startup if hash changed; show index status in UI |
| Examples that mislead | Medium; synthetic examples inflate evals ~10× and can teach wrong arguments | Examples only from verified successful traces; cap 1–3 per tool; A/B test example on/off |
| Overlapping tools confuse selection | High below 50 tools | ToolScope-style merge/rename pass; distinct verbs in names; "when not to use" in descriptions |
| Embedding model ≠ tool semantics | Medium (ToolRet: MTEB rank barely transfers) | Measure Recall@5 on your data for 2–3 embedders before committing; freeze the winner |
| Small model never calls `search_tools` | Medium | Don't rely on it — do retrieval in the harness upfront; keep `search_tools` as backup only |
| Constrained decoding conflicts with tools | Certain on Ollama (see above) | Validate args in harness; don't combine `tools` + `format` in one call |
| Ungrounded self-correction loops | Medium; degrades accuracy, burns tokens | Retry only on external errors; cap 2; never let the model judge its own reasoning alone |
| Permission / destructive-tool exposure | High if MCP servers are user-added | Filter by permission *before* ranking; risk-label tools; confirm destructive calls |

**What NOT to do:** don't fine-tune a model before you have retrieval + evals (you'll bake in today's toolset); don't use dense-only retrieval; don't trust synthetic evals; don't ship Chroma as the store for a desktop app; don't put 40 schemas back in context "just in case" — that defeats the whole design.

## Implementation status — PR #93 (merged 2026-11-17)

The plan is implemented on branch `feat/tool-rag-local-efficiency` (PR [#93](https://github.com/PockPock9/PockPockAgent/pull/93), head `2a0c210`). It is **merged** (2026-11-17, squash merge; main head `2a0c210`).

Since then: PR #94 (plan-and-sequence) and PR #95 (agentic Phase 1: eval harness, skill memory, verifier) are merged and released in 0.2.4; the executor zero-tools bug (#92) is fixed in 0.2.5. **Validated live on 2026-11-21**, and the bugs found are fixed in PR #108 (including the planner timeout): see [[R&D Research|R-and-D-Research]] → Validation.

**What shipped (Tool-RAG Phases 1–4):**

- `ToolRetriever` in the FastAPI backend (`backend/projects/agent_tools/tool_retriever.py`): hybrid BM25 + optional dense retrieval, progressive disclosure (top 8 full schemas by default), deterministic routing for high-confidence intents, always-on core tools. Flag `POCKPOCK_TOOL_RETRIEVAL_ENABLED` (default on).
- **Permission/risk filtering before ranking** — risk comes from each tool contract's side effect, fail-closed to high; full-access tools are invisible to default-mode runs.
- **`search_tools` escape-hatch tool** (registry now 15 tools): the model can discover tools mid-task; matches hydrate into the next turn (recorded as a `tool_search_hydration` event).
- **Context compaction in the agent loop at 75% of a 32K window** — over-long tool outputs truncated at source, old results pruned to stubs, structured summary of the old portion. All thresholds named constants, env-overridable (`POCKPOCK_COMPACT_AT_FRACTION`, default 0.75).
- **Eval harness** (`backend/scripts/evaluate_tool_retrieval.py`): 34 synthetic + **97 real requests** (89 verbatim from the 1,000-scenario set, 7 file-work, 1 skills/MCP), each traced in `backend/scripts/tool_retrieval_real_cases.md`.

**Measured results (2026-11-18, keyword-only path — no embedding model installed):**

| Measure | Plan target | Measured |
|---|---|---|
| Recall@5 (combined, 131 cases) | ≥ 95% | **0.992** |
| Recall@5 (real-only, 97 cases) | ≥ 95% | **0.990** |
| Recall@10 | — | **1.000** |
| Schema tokens / turn | −50–80% | **~1,909 → ~1,227 (−36%)** |
| Retrieval latency | < 50 ms | **mean ~0.44 ms** |

The −36% token saving is below the plan's −50–80% target — because the registry has only 15 tools, so the full-schema baseline is already small; the saving grows as tools are added. The one real miss at @5 is scenarios-1000 #405 (a genuinely ambiguous single-page vs multi-page research request). Backend **334/334 tests pass** (re-run 2026-11-18); desktop **41/41 unit tests pass**. Full detail: `docs/features/tool-retrieval.md` in the repo.

**Not verified live (as of PR #93 — see the 2026-11-21 update below):**

- **Dense path untested** — `nomic-embed-text-v2-moe` is not installed; its Ollama pull fails at the manifest fetch on this VM, so the eval runs keyword-only and no dense numbers exist yet.
- **`search_tools` hydration and compaction in a real agent run** — a full agent run on this VM is blocked by the known planner-timeout bug (out of scope for this implementation); needs Kan's PC or that fix.
- **CI status on the new commit was not checked.**

**Update 2026-11-21 (validated on the RTX 4070 SUPER PC):** the dense path is now measured —
with `nomic-embed-text-v2-moe` installed, Recall@5 is **1.000** (keyword-only 0.992) at ~195 ms per
query, above the 50 ms target. `search_tools` was called by the model in a real agent run. Compaction was
not triggered by the short live tasks. See [[R&D Research|R-and-D-Research]] → Validation.

## Could not verify

- **Anthropic Tool Search accuracy/token numbers** (77k→8.7k; Opus 4 49→74%, Opus 4.5 79.5→88.1%): reported in Anthropic docs via secondary summaries; the primary Anthropic page was not fetched in full in this session. Treat as vendor measurement on Anthropic's own evals.
- **The "3× tool-selection improvement" attributed to langgraph-bigtool**: originates from a social-media video, not a published benchmark; no benchmark data exists from the authors. Not used as evidence above.
- **Perplexity 72% figure**: one team's report (three servers, 143k/200k tokens), widely requoted; no independent replication found.
- **Qwen3.5 BFCL-V4 66.1 / TAU2 79.1**: maker-reported scores from Alibaba model cards (Octaneural summary); not independently reproduced here.
- **Deterministic-routing throughput claims** (50–80% traffic, <8ms p95): practitioner blog claims only.
- **No head-to-head benchmark of sqlite-vec vs LanceDB vs Chroma at 40-tool scale** exists — at this scale all are effectively instant; the choice is about persistence, hybrid search, and packaging, not speed.
- **OpenClaw's current built-in tool handling**: no evidence found of a native tool-RAG/retrieval layer in OpenClaw core as of Nov 2026; the CLI/`TOOLS.md` pattern is community practice, not a framework feature. Verify against the OpenClaw version you pin.

## Sources

- ToolRet (ACL 2025): https://arxiv.org/abs/2503.01763 · notes: https://en.papernotes.org/ACL2025/llm_evaluation/retrieval_models_arent_tool-savvy_benchmarking_tool_retrieval_for_large_language/ · code: https://github.com/shizhl/Tool-Retrieval-Benchmark
- BFCL: https://gorilla.cs.berkeley.edu/leaderboard · paper: https://proceedings.mlr.press/v267/patil25a.html · tracker: https://www.llmreference.com/benchmark/bfcl
- ToolBench/ToolLLM: https://github.com/muhammadsaqlainaslam/my-llm-wiki/blob/HEAD/wiki/ToolLLM.md · arXiv:2307.16789
- Seal-Tools: https://www.alphaxiv.org/benchmarks/soochow-university/seal-tools · https://github.com/fairyshine/Seal-Tools
- ToolScope (ACL 2026): https://worker-throbbing-queen-a5b0.fuxxaway.workers.dev:443/https/aclanthology.org/2026.acl-long.1573.pdf · arXiv:2510.20036
- Graph RAG-Tool Fusion: https://arxiv.org/pdf/2502.07223
- ToolReAGt: https://pub-fad10fba280c45dba0823fd585acc08c.r2.dev/pdf/doi-10.18653-v1-2025.knowllm-1.7.pdf?v=1789076633
- TinyAgent: https://arxiv.org/html/2409.00608v3 · https://github.com/SqueezeAILab/TinyAgent
- TinyLLM: https://arxiv.org/pdf/2511.22138v1
- OPT-350M SFT (AAAI 2026): https://en.papernotes.org/AAAI2026/llm_reasoning/small_language_models_for_efficient_agentic_tool_calling_outperforming_large_mod/
- Anthropic Code Execution with MCP: https://www.anthropic.com/research/code-execution-with-mcp
- Anthropic Agent Skills: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Anthropic Tool Search (secondary): https://www.sanity.work/glossary/deferred-mcp-tool-schema-loading · https://github.com/derob98/ailmanac/blob/HEAD/docs/claude-code/mcp-token-cost.mdx
- Microsoft tool-space interference: https://www.microsoft.com/en-us/research/blog/tool-space-interference-in-the-mcp-era-designing-for-agent-compatibility-at-scale/
- Context tax (Apideck/Perplexity): https://pengen.diewe.workers.dev/apideck/your-mcp-server-is-eating-your-context-window-theres-a-simpler-way-315b
- langgraph-bigtool: https://github.com/langchain-ai/langgraph-bigtool · review: https://www.reviewramble.com/github-repos/langgraph-bigtool
- Haystack SearchableToolset: https://docs.haystack.deepset.ai/docs/searchabletoolset
- LlamaIndex tool retrieval: https://developers.llamaindex.ai/python/examples/agent/openai_agent_retrieval/
- OpenClaw MCP: https://dev.to/ollieb89/how-openclaw-implements-mcp-for-multi-agent-orchestration-36hk · https://capodieci.medium.com/ai-agents-012-mcp-is-eating-your-agents-brain-why-openclaw-uses-clis-instead-of-schemas-a1eadc318c6e
- Magentic-One: https://dev.to/alex_aslam/magentic-orchestration-explained-why-microsofts-pattern-outperforms-naive-supervisor-3dkn
- mcp-tool-rag: https://glama.ai/mcp/servers/rafae-gill/mcp-tool-rag/tree
- ToolSEE: https://www.preprints.org/manuscript/202512.1744
- Online-Optimized RAG: https://www.alphaxiv.org/abs/2509.20415v2
- RAG-Repair: https://www.alphaxiv.org/abs/2510.17874v1
- Structured Reflection: https://www.alphaxiv.org/abs/2509.18847
- Reflection pattern survey: https://toolhalla.ai/blog/reflection-pattern-ai-agents-2026
- Embeddings: https://supermemory.ai/blog/best-open-source-embedding-models-benchmarked-and-ranked/ · https://llmwiki.hu/comparisons/embedding-models · https://www.localmalik.site/blog/local-rag-embeddings
- Vector stores: https://www.recal.so/blog/local-vector-database-rag-tier-list-2026 · https://taku.ai/blog/chroma-alternatives · https://github.com/upayanghosh/synapse-oss/blob/HEAD/.planning/research/vector_db_benchmarks.md · https://d-central.tech/self-hosted-vector-databases/
- Ollama constrained decoding: https://github.com/brady-ch/rlm/blob/HEAD/.planning/research/TOOL-CALLING-CONSTRAINED-DECODING.md · https://intelligibberish.com/articles/local-llm-structured-output-and-tool-use/
- Small-model evidence (secondary): https://www.octaneural.com/research/small-language-models-ai-agents-2026-evidence · https://huggingface.co/datasets/Manojb/small-llm-tool-use-bench · https://github.com/ssimonsen0202/berserk_mcp/blob/HEAD/evals/model-eval-plan.md
- Deterministic routing (practitioner): https://www.neurals.ca/deep-dive/algorithms/naive-bayes/ · https://hackernoon.com/i-fixed-voice-latency-by-routing-before-reasoning · https://blog.michaelsam94.com/agent-tool-selection-routing/
- Skill-library scaling warning: https://www.hxallai.com/en/research/skill-libraries/
- graph-tool-call: https://glama.ai/mcp/servers/SonAIengine/graph-tool-call