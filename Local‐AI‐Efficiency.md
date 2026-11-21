# Local AI Efficiency

How to run local AI efficiently on **RTX 4070 12 GB VRAM, AMD Ryzen 7, 32 GB RAM, Windows + WSL2**, for PockPock Agent (Python FastAPI backend, Electron UI, local Ollama, OpenClaw / NemoClaw modes, MCP servers, long agent loops).

Part 1 read 2026-11-17; Part 2 read 2026-11-17. Evidence tiers: ✅ benchmark / peer-reviewed, 🏭 vendor, 👥 community / practitioner. Most sources were web-index/search results; one page (bigiron.cc) was read live in Part 1. Tok/s figures vary ±20–30% with driver, RAM speed, context, and build.

## The headline finding

Since May 2026 **Ollama *is* llama.cpp for GGUF models** (Ollama PR #16031, merged 2026-05-29, removed Ollama's own engines and made `llama-server` the only engine for GGUF; Ollama 0.30 announced the return to llama.cpp). There is no faster engine to switch to for a single-user desktop app — the wins are all in configuration: offload placement, KV-cache quantisation, context size, the thinking toggle, model choice.

- Measured proof: Llama 3.1 8B Q4 at **76 tok/s on an RTX 4070 12 GB** (llama.cpp b4280, 2K ctx, FlashAttention); figures are "practically identical in Ollama or LM Studio on the same machines, since the compute engine is the same." Source: https://bestllmfor.com/guide/llama-cpp-guide-complet/ (👥)
- Sources: https://www.wthrajat.com/blogs/choosing-a-serving-engine/ · https://www.betterclaw.io/blog/ollama-vs-lm-studio

**Implication:** keep Ollama as the default backend (zero migration cost), add an optional direct `llama-server` backend for power users who need the tuning flags Ollama hides (`--n-cpu-moe`, `--moe-cache-mib`). Expose llama.cpp tunables — context, KV quant, `think`, draft/MTP — as app settings instead of swapping engines.

## Ranked plan (Part 1, by impact)

| # | Change | Expected impact |
|---|---|---|
| 1 | Default `think: false` for classification, tool-call and simple-chat turns; thinking on only for hard reasoning | Biggest latency win — a 200-token direct answer can become 1,500+ tokens with thinking on. Filed as issue #86. |
| 2 | Run MoE via llama-server with `--n-cpu-moe` tuned to the lowest N that fits (never naive `-ngl 99` on an oversize model on Windows) | Up to ~5× generation speed vs naive full offload (11 → 54 tok/s measured on a 12 GB card) |
| 3 | Adopt llama.cpp v0.7.0+ and `--moe-cache-mib` (~10% of expert weights) for offloaded MoE | 1.5–2.2× decode on offloaded MoE |
| 4 | KV-cache `q8_0` + FlashAttention (`-fa`), context sized to need (8–16K for MoE, 16–32K for 8B) | ~50% less KV VRAM, freeing VRAM for experts/layers |
| 5 | Model routing: small fast model for triage/simple turns, big model only for reasoning | 2–4× faster on most turns, less context burn |
| 6 | Prompt/prefix caching (`cache_prompt`, `--cache-reuse 256`) + stable system prompt/tool schemas | 30–50% lower time-to-first-token on repeat agent turns |
| 7 | Agent-loop context hygiene: truncate tool outputs, prune old results, summarise-and-compact at ~85–90% of window, persist state to files | Prevents quadratic re-prefill cost and KV-cache blow-up; the dominant cost in long agent sessions |
| 8 | Enable MTP/speculative decoding where the model ships an MTP head (Qwen3.5/Qwen3-Next/Qwen3.8) | Up to ~2× generation on those models; skip draft-model spec decode for older models (often ≤1× on consumer GPUs) |
| 9 | Upgrade RAM to 64 GB **only if** running offloaded MoE (Qwen3-30B) or two models at once; otherwise 32 GB is fine | Enables Q4 MoE + bigger cache/context; no benefit for dense 8–14B models |
| 10 | Keep Ollama as default; expose llama-server as an advanced backend; skip vLLM/SGLang on the desktop | Avoids WSL2/Linux-only serving stacks with no single-user gain |

## Runtimes

| Runtime | Fit for PockPock Agent |
|---|---|
| **Ollama** (GGUF, OpenAI-compatible `/v1` on :11434) | **Default backend.** One-command install/pull, model registry, native tool calling since v0.3.0 (Jul 2024), `think` toggle. Hides tuning knobs; default context only 4K on cards <24 GB; auto-offload can hit the Windows fallback trap. |
| **llama.cpp `llama-server`** (GGUF) | **Advanced/optional backend.** Full control: `-ngl`, `--n-cpu-moe`, `--moe-cache-mib`, `-ctk/-ctv`, `-fa`, `--cache-reuse`, parallel slots, GBNF/JSON-schema structured output, speculative decoding, router mode, Anthropic Messages API. v0.7.0 moved the default port **8080 → 9931** — check hardcoded llama-server URLs. |
| **vLLM** | **Not for the desktop app.** PagedAttention + continuous batching; ~16–20× Ollama concurrent throughput (Red Hat A100 benchmark: 793 vs 41 tok/s, P99 80 ms vs 673 ms — 🏭/👥). Linux/WSL2 only, GGUF support experimental, optimises concurrency not single-stream latency. Source: https://phosailabs.com/blog/best-local-llm-tools-2026 |
| **SGLang** | **Not for the desktop app** today; most interesting to revisit if the app ever runs a Linux/WSL2 server mode. RadixAttention prefix cache (85–95% hit on few-shot workloads vs 15–25% for vLLM). Single-user WSL2 test: SGLang Qwen3.5-2B 56.8 tok/s vs llama.cpp 60.5 tok/s — "no engine win." Source: https://github.com/allanschramm/local-model-autotuning/blob/HEAD/docs/discovery/fastest-tps-inference-engine.md |
| **LM Studio** | Reference/competitor, not a backend. Proprietary licence (no redistribution/hosting as a service). Same-GPU, same-day (RTX 5080, Aug 2026): llama.cpp decoded 2–6% faster than Ollama; Ollama decoded 5–11% faster than LM Studio. Source: https://techfuelhq.com/data/llm-server-compare/ |
| **ExLlamaV3** | Watch only; not worth a format split (EXL3-only, small catalogue, no verified 12 GB head-to-head vs llama.cpp in Part 1). See Part 2 below for its long-context lane. |

## MoE offloading — what works on 12 GB VRAM + 32 GB RAM

**Core rule:** total parameters set memory; active parameters set speed. Qwen3-30B-A3B is 30B total but only ~3B active per token, so it generates at small-model speed while needing big-model memory.

| Model | Total / active | Quant | Weights | Fits 12 GB? | Realistic speed on RTX 4070 12 GB |
|---|---|---|---|---|---|
| Qwen3-30B-A3B | 30.5B / 3.3B (128 experts, 8/token, 48 layers) | Q4_K_M | ~18.6 GB file; ~21 GB with 8K KV + overhead | No — offload required | ~8–12 tok/s with plain layer offload (👥 estimate) |
| Qwen3-30B-A3B | as above | Q3_K_M | 13.7 GB | Barely over — needs small expert spill | 54 tok/s gen / 1,254 tok/s prefill with `--n-cpu-moe 12` (RTX 5070 12 GB, Windows, measured in llama.cpp PR) |
| GPT-OSS-20B | 20.9B / 3.6B (32 experts, 4/token) | MXFP4 native | 12.1 GB GGUF / 13.8 GB Ollama; ~15 GB at 8K ctx | No — partial offload | All-GPU reference 133 tok/s on 2× RTX 5060 Ti (not a 4070 figure). Q3_K_M (~9.5 GB weights) is the 12 GB fallback |
| DeepSeek-R1-Distill-Qwen-14B | 14.7B dense | Q4_K_M | 8.9 GB; ~11.1 GB total at 8K ctx | **Yes, fully** | ~28–34 tok/s; 8–16K ctx |

Sources: https://www.bigiron.cc/guides/llama-cpp-vram-tuning-for-moe-models-on-gpu (read live) · https://www.gpufits.com/en/guides/moe-models-hardware-requirements/ · https://smeltcore.com/recipes/qwen3-35b-moe-on-rtx-4070-80-tok-s-local-llm-guide/ · https://localaimaster.com/models/gpt-oss · https://www.boundarylabs.org/benchmarks.html

### The Windows trap — why naive offload is 5× slow

On Windows, NVIDIA's System Memory Fallback silently backs an oversize CUDA allocation with host RAM and pages it over PCIe. Measured in the llama.cpp PR that added `--n-cpu-moe` to `llama-bench`: Qwen3-30B-A3B Q3_K_M (13.70 GiB) on a 12 GB RTX 5070 — `-ngl 99` alone: **11.09 tok/s** gen / 378 tok/s prefill; `-ngl 99 --n-cpu-moe 12`: **54.04 tok/s** / 1,253.6 tok/s (**4.87× / 3.31×**). Rule: use the lowest N that fits. Source: https://aliteq.com/n-cpu-moe-llama-cpp-what-it-actually-does

Techniques, in order of importance:

- **`-ngl` (whole-layer offload) is the wrong tool for MoE.** `-ngl 99` OOMs on an oversize model; low `-ngl` puts latency-critical attention on the CPU and tanks speed.
- **`--n-cpu-moe N` / `--cpu-moe` (the right tool).** Keeps experts of the first N layers in system RAM; attention, router, norms, KV cache stay on GPU. `--cpu-moe` = all experts on CPU (safe start); `--n-cpu-moe N` = tunable dial. Start with high N, confirm it loads, lower N stepwise until VRAM is nearly full — lower N is faster. BigIron's 12 GB recipe: `llama-server -m qwen3-30b-a3b-q4_k_m.gguf -ngl 99 --n-cpu-moe 20 -c 8192`, then tune N down.
- **`--moe-cache-mib` (llama.cpp v0.7.0, tagged 2026-10-15).** An LRU cache in VRAM for CPU-resident experts: cache hits run the expert matmul on GPU, only misses cross PCIe. Size at ~10% of total expert weights (~1.5–2 GB for Qwen3-30B on 12 GB). Measured: up to **2.2× decode** (RTX 5090: 30.8 → 67.8 tok/s), typically 1.5–1.8× (RTX 4090: ~25 → 40.7 tok/s, 77% hit rate) on a 93.7 GB Qwen3.8-Flash-Next model. Caveats: **decode only, batches ≤32 tokens, no prefill/TTFT gain**; the cache competes with layers/KV cache for the same VRAM. Also `--moe-cache-cpu-share` and `scripts/moe-cache-tune.py`. Sources: https://blogs.a2techify.com/ai/engineering/2026/10/21/llama-cpp-moe-gpu-cache.html · https://www.aicoderscope.com/blog/llama-cpp-v0-7-0-coding-backend-guide-2026/ · https://www.runaihome.com/blog/llama-cpp-v0-7-0-moe-cache-gpu-guide-2026/
- **RAM bandwidth is the ceiling for offloaded MoE.** Every token reads its selected experts from RAM (~16 MB/token for Qwen3-30B: 8 experts × ~2 MB). DDR4-3200 dual-channel ~50 GB/s is acceptable; DDR5-6000 dual ~90 GB/s is good. Core count matters less than bandwidth.
- **Context limits on 12 GB:** Qwen3-30B is 32K-native (YaRN to 131K) but practical context with offload is **8–16K**; GPT-OSS-20B is 128K-native but ~15 GB at 8K ctx already exceeds the card. Keep `-c` as small as the task allows.
- **Do not quote:** a "validation report" claiming GPT-OSS-20B Q3_K_M at 156 tok/s / 40K ctx on an RTX 4070 states in its own fine print that figures are "calculated from published specs, not benchmarked." Source: https://www.gpupartner.com/tools/vram-calculator/gpt-oss-20b/report-rtx-4070.pdf (modelled, not benchmarked)

## Quantisation — Q4_K_M is the knee

llama.cpp's own perplexity table (Llama-3-8B vs FP16; lower is better):

| Quant | Bits/weight | Size (8B model) | Δ perplexity | Verdict |
|---|---|---|---|
| Q8_0 | 8.5 | 7.95 GiB | +0.003 | Near-lossless; use for 8B models that fit |
| Q6_K | ~6.6 | ~6.6 GiB | +0.02 | Near-lossless |
| Q5_K_M | ~5.5 | ~5.4 GiB | +0.06 | Best quality if it fits |
| **Q4_K_M** | **4.89** | **4.58 GiB** | **+0.175** | **Default — the knee of the curve** |
| IQ4_XS | 4.46 | 4.17 GiB | +0.228 (imatrix) | ~Q4_K_M quality, ~9% smaller — best when VRAM is the binding constraint |
| Q3_K_M | 4.00 | 3.74 GiB | +0.657 | Noticeable loss; ~4× the loss of Q4 |
| IQ3_M | 3.76 | 3.52 GiB | +0.667 (imatrix) | ≈ Q4_K_S quality at 3-bit size; better than Q3_K_M per byte |
| Q2_K | ~2.7 | ~2.9 GiB | +3.52 | Cliff — 20× Q4's loss; avoid for agents |

Sources: https://axiomi.si/guides/gguf-quantization-explained · https://www.logeshwaran.org/2026/10/gguf-quantization-types-explained.html · https://tools.cooconsbit.com/en/articles/llm-quantization-quality-loss-gguf-guide-en

- **Speed:** Q4_K_M generates ~2.5× faster than FP16 on the same hardware (llama.cpp table: 72 vs 29 tok/s, Llama 3.1 8B) and is ~95–97% of FP16 quality at ~35% of VRAM. Q8_0 is ~50.9 tok/s in the same table.
- **For reasoning/tool-calling models: stay at Q4_K_M or above.** Below Q4, error rates rise in long reasoning, maths and code; "I wouldn't trust it for tool calls, where one broken quote in the JSON is a failed request." IQ quants (imatrix-calibrated) beat K-quants at the same bit-width — IQ4_XS instead of Q4_K_M, IQ3_M instead of Q3_K_M. Unsloth Dynamic (UD) quants are a newer mixed-precision variant worth checking per-model.
- **MXFP4 (GPT-OSS only):** 4.25 bits/weight; OpenAI trained the expert weights directly in MXFP4, so there is no post-training requantisation loss — Ollama ships only the MXFP4 tag (`gpt-oss:20b`, 13.8 GB); there are no Q4/Q8 Ollama tags.
- **Bigger model at Q4 usually beats a smaller model at Q8** — prefer Qwen3-30B-A3B Q4/Q3 over an 8B at Q8 for reasoning, and an 8B at Q8 over an 8B at Q4 for exact JSON/code when it fits.
- **Quality caution on aggressive MoE quants:** in one small independent 15-scenario suite (2× RTX 5060 Ti), the fastest config (Qwen3-30B Q3_K_M all-GPU, 121.5 tok/s) was also the worst-quality (1.87/5), and every MoE checkpoint scored well below dense models. Small/niche suite — do not generalise to "MoE is bad", but do not ship Q3_K_M as the default agent model without testing tool-call reliability on the app's own tasks. Source: https://github.com/randomchaos7800-hub/inference-research/blob/HEAD/tower/moe/FINAL-REPORT-2026-07-14.md

## Other efficiency techniques (Part 1)

| Technique | What it does | Status / numbers for this setup |
|---|---|---|
| **Speculative decoding (draft model)** | Small draft model proposes tokens; target verifies in parallel | Often **not** profitable on bandwidth-bound consumer GPUs: PLaMo-2 study on M4 Pro — best case 0.99×, worst 0.29× despite up to 90% acceptance; only model-free n-gram (prompt-lookup) drafting helped (1.21× on translation). Test before shipping. Source: https://rajagurunath.github.io/pfn-plamo-inference-study/spec-decode-plamo2.pdf |
| **MTP (multi-token prediction) heads** | Model's own trained extra heads act as the draft — ~1 extra layer, not a separate model | **The spec-decode path that works.** Qwen3.8-27B on RTX 4090: Ollama MTP on 95.5 tok/s vs 47.7 off (~2×); llama.cpp MTP ~103–113 vs 47 without. Ollama's default Qwen3.8 tag already enables it (`draft_num_predict 4`). Shipped in Qwen3.5/Qwen3-Next/Qwen3.8, GLM-5, Nemotron 3. Sources: https://computingforgeeks.com/run-qwen3-8-27b-locally/ · https://zolotukhin.ai/blog/2026-05-08-why-mtp-heads-are-the-speculative-decode-draft-qwen3-a3b-deserves/ |
| **KV-cache quantisation** | `-ctk q8_0 -ctv q8_0` halves KV vs FP16; `q4_0` halves again | Negligible quality loss at q8_0; the cheapest way to buy context/expert VRAM on a 12 GB card. Requires FlashAttention for the quantised kernels. |
| **FlashAttention (`-fa`)** | Faster attention + smaller KV memory | On by default in recent llama.cpp for supported quants; also enables quantised KV kernels. `GGML_CUDA_GRAPH_OPT=1` claimed up to +35% generation in one eval report (unverified, single source). |
| **Prompt / prefix caching** | Reuse KV for the shared system-prompt + history prefix instead of re-prefilling every turn | llama-server: `cache_prompt: true` per request + `--cache-reuse 256` (KV shifting) — claimed 30–50% TTFT reduction for shared prefixes; `--cache-ram` defaults to 8 GB of older prompts in RAM. None of these change tok/s once generation starts — they cut TTFT. |
| **Continuous batching / parallel slots** | llama-server `-np` parallel slots; vLLM/SGLang paged batching | Matters when the app runs parallel subagents or background tasks; for one foreground chat it adds little. Keep slots = 1–2 on 12 GB (each slot costs KV VRAM). |
| **Context compression / summarisation** | Agent loop hygiene, not a kernel | The dominant cost in long sessions: the full transcript is re-sent every turn, so cumulative input grows quadratically without caching. Ladder (cheapest first): (1) truncate tool outputs at source, keeping head+tail; (2) prune/microcompact old tool results, keeping the call record; (3) LLM-summarise the old portion with an intact recent tail (20–30% / 2–20K tokens) and a structured summary (intent, pending tasks, file/code state); (4) persist durable state to files re-read after compaction (AGENTS.md / MEMORY.md pattern). Compaction triggers: Claude Code ~89% of window, OpenCode 96–99%, Gemini CLI ~50%. **Compaction invalidates the KV cache** — compact rarely and at controlled moments. Use a cheap model for the summariser. Sources: https://codex.danielvaughan.com/2026/04/10/context-compaction-showdown-coding-agents/ · https://harness.ghdaru.com.br/en/pdf/04-compaction.pdf |
| **Model routing** | Small fast model for triage/simple turns; big model for reasoning | The highest-leverage app-level optimisation. Small MoE models are extremely fast (e.g. LFM2.5-8B-A1B, 1B active: 178.5 tok/s measured on an 8 GB-class host). Route by task and *within* a turn: cheap model drafts the tool call, big model verifies/answers. |
| **Disabling reasoning (`think: false`)** | Skip chain-of-thought generation | Qwen3 thinking is **on by default in Ollama**; disable via `--nothink` / `--think=false`, `/set nothink`, or API `"think": false`. "A response that would be 200 tokens in direct mode might generate 1,500+ tokens with thinking enabled" — thinking is the single biggest speed variable for Qwen3. Always pass `think: false` for structured JSON/tool calls (thinking can break schema adherence). Qwen3.5 small models have thinking off by default. GPT-OSS uses a reasoning-effort setting (low/medium/high) — use `low` for tool calls. DeepSeek-R1 distills **always** emit `<think>` traces and cannot be switched off. Sources: https://www.serverman.co.uk/ai/ollama/ollama-thinking-mode/ · https://camwebb.dev/posts/maximizing-ollama-inference-speed-on-m4-mac-mini/ |
| **Grammar-constrained decoding** | GBNF grammar forces valid JSON tool-call arguments | llama-server native; Ollama relies on the model's training (no constraint enforcement). For reliability-critical tool use, prefer the llama-server path or a model with strong native tool training. Source: https://sumguy.com/function-calling-local-llms/ |

## Recommended model stack (Part 1 — first pass)

Part 2 updates the heavy-agent and triage picks (see below); this stack is kept for its memory math.

| Role | Model | Quant | VRAM | Context | Notes |
|---|---|---|---|---|---|
| Daily driver / router / triage | Qwen3-8B (`qwen3:8b`) | Q4_K_M | ~5.2 GB | 16–32K | Native tools + thinking toggle; 40+ tok/s class; fits with room to spare |
| Fast alternative | Qwen3.5-9B | Q4_K_M | ~6 GB | 32K | Thinking off by default; newer hybrid architecture; check GGUF availability for the exact tag |
| Reasoning (fits fully) | DeepSeek-R1-Distill-Qwen-14B (`deepseek-r1:14b`) | Q4_K_M | ~8.9 GB | 8–16K | ~28–34 tok/s; always thinks — budget for long traces |
| Heavy agent (offloaded MoE) | Qwen3-30B-A3B-Instruct-2507 | Q3_K_M (+ `--n-cpu-moe`, `--moe-cache-mib`) | 12 GB (spill to RAM) | 8–16K | Via llama-server, not Ollama defaults |
| Heavy agent alternative | GPT-OSS-20B (`gpt-oss:20b`) | MXFP4 native (or Q3_K_M GGUF) | ~12–15 GB (spill) | 8–16K | Native tool calling + adjustable reasoning effort; quality reports are mixed — A/B test on the app's tasks |

Concrete commands (llama-server path):

```bash
# Qwen3-30B-A3B on 12GB: attention on GPU, experts spilled, KV quantised
llama-server -m Qwen3-30B-A3B-Instruct-2507-Q3_K_M.gguf \
  -ngl 99 --n-cpu-moe 12 --moe-cache-mib 1536 \
  -c 16384 -fa --cache-type-k q8_0 --cache-type-v q8_0 \
  --cache-reuse 256
# Tune --n-cpu-moe down from 12 until VRAM is nearly full; tune --moe-cache-mib up if VRAM remains.
# Ollama path (simpler, less control):
ollama pull qwen3:8b && ollama run qwen3:8b --nothink
ollama pull deepseek-r1:14b
ollama pull gpt-oss:20b
```

Ollama notes: set a larger context via Modelfile (`PARAMETER num_ctx 16384`) — the default is 4K on <24 GB cards; set `OLLAMA_KEEP_ALIVE` to keep the model resident between agent turns (avoids reload latency); `OLLAMA_NUM_PARALLEL=1` on 12 GB unless parallel subagents are needed.

## Part 2 — what is new in 2026 beyond Part 1

Ranked by impact for this machine and this app. Confidence flags: **[V] verified benchmark** (named hardware, method, same-harness), **[C] community claim** (one rig / one author, plausible, not independently replicated), **[M] vendor/marketing** (model card / vendor blog / whitepaper).

| Rank | Move | Expected gain on RTX 4070 / 32 GB | Confidence | Effort |
|---|---|---|---|
| 1 | **Switch main model to Qwen3.6-35B-A3B** (replacing Qwen3-30B-A3B); keep Qwen3.5-9B as triage/router | Same ~37–39 tok/s, but +27% Terminal-Bench, +37% MCPMark, +43% frontend-gen vs Qwen3.5-35B — same speed, materially smarter agent | [V] speed on 4070, [M] benchmarks | Low — swap GGUF |
| 2 | **Turn on native MTP speculative decoding** for Qwen3.6/3.8 (and test DFlash2 as the next step) | +42% (Qwen3.6, RTX 3070) to +60% (Qwen3.8-27B, RTX 3090) decode; DFlash2 +81% in llama.cpp, ~2.6× in vLLM | [V] single-rig, [C] generalisation | Low–medium |
| 3 | **Fix prefix-cache + MCP-schema hygiene** (the three llama.cpp cache layers, byte-identical prefix, tool-search / lazy MCP) | Second-turn prefill 27 s → ~0.3 s in one documented case; MCP schemas alone can eat 72% of context | [C] case study + [M] Perplexity measurement | Low (config + harness code) |
| 4 | **Context discipline: mask/trim tool results before summarising; subagent distillation; cap tools per turn** | 52% cost cut with +2.6% solve rate (masking); subagent 6,100 → 420 tokens returned | [V] JetBrains study (cited), [C] harness docs | Medium (harness code) |
| 5 | **Test FreeToken as a second lane for MoE** (WSL2/Linux only, experimental) | 1.8–2.3× llama.cpp for MoE that does not fit VRAM; 39 tok/s for 35B MoE on an 8 GB laptop GPU | [M] paper + [C] explainers | Medium–high, experimental |
| 6 | **Test ExLlamaV3 as a long-context lane only** | +20–35% decode at 65–200K ctx; 20–40× faster multi-conversation cache switch; prefill up to 3× | [C] several rigs, one with corrected 1.7× inflation | Medium; do NOT replace Ollama for agents yet |
| 7 | **Do NOT chase NVFP4/FP4 on this card; use FP8 only via vLLM/SGLang/TRT-LLM, GGUF Q4_K_M / IQ4_XS in llama.cpp** | NVFP4 on Ada: no speedup, up to 2× slower than FP8 | [V] NVIDIA docs | Low — avoid a trap |
| 8 | **RAM 32 → 64 GB only if you want Qwen3.8-Flash-Next / Strata or gpt-oss-120B; otherwise spend nothing** | Zero decode gain for GPU-resident models; unlocks 125B-class MoE at 48–94 tok/s via Strata | [C] Strata README + guides | Hardware purchase |
| 9 | **Keep models on NVMe inside WSL2 ext4 (never `/mnt/c`); raise WSL2 RAM cap; accept WSL2 ≈ native** | /mnt/c disk is 30–50% speed; GPU inference 90–100% of native | [C] conflicting measurements, consensus | Low |
| 10 | **Local RAG: LanceDB embedded (or Qdrant if a server is acceptable); drop Chroma for production** | 8.1 ms p95, 0.4 GB/1M vectors (LanceDB) vs Chroma 12.4 ms / 1.8 GB | [C] VectorBench Sep 2026 | Low–medium |

**One-sentence verdict:** the biggest 2026 wins for this rig are not a new engine — they are a newer *model family* (Qwen3.5/3.6 hybrid + MTP), speculative decoding on top of it, and agent-harness hygiene (prefix cache + MCP/tool-result discipline). Engine switching (FreeToken, ExLlamaV3, TensorRT-LLM) is a second lane to test, not a replacement for Ollama/llama.cpp today.

### New models

The 2026 pattern is unambiguous: **sparse MoE + hybrid linear attention (Gated DeltaNet) + native MTP**. Active parameters, not total parameters, set speed; total parameters set RAM/VRAM fit.

- **Qwen3-Next (Sep 2025) [M]:** 80B total, **~3B active (3.7%)**, 512 experts (10 routed + 1 shared), 48 layers in a repeating 3× Gated DeltaNet + 1× gated full attention block, 262K ctx (1M via YaRN), native MTP. Vendor: >10× throughput vs Qwen3-32B beyond 32K ctx, ~4× decode at 4K. **Catch:** 80B total at Q4 is ~45 GB — it does **not** fit 12 GB VRAM + 32 GB RAM comfortably; it is a FreeToken/Strata/offload model, not a drop-in 4070 model. Its importance is as the *design* that Qwen3.5/3.6 inherited. Sources: https://www.alibabaCloud.com/blog/qwen3-next-towards-ultimate-training-%26-inference-efficiency_602580 · https://projectcozy.me/blog/qwen3-next-80b-a3b-instruct-guide
- **Qwen3.5 (Feb 2026) and Qwen3.6 (Apr 2026) [M/V]:** Qwen3.5 family: 397B-A17B flagship, 122B-A10B, **35B-A3B, 27B dense, 9B/4B/2B**. All use the 3:1 Gated DeltaNet hybrid. Vendor claim: 8.6× faster decoding at 32K, 19× at 256K vs Qwen3-Max — **not independently replicated** [M].
  - **Qwen3.5-35B-A3B:** 35B total / 3B active, 256 experts (8+1), 262K ctx. Community: **44.3 tok/s at 100K ctx on RTX 5060 Ti 16 GB** (llama-bench) [C]; TAU2-Bench 81.2, AndroidWorld 71.1 [M].
  - **Qwen3.5-27B (dense):** MMLU-Pro 86.1, GPQA Diamond 85.5, SWE-bench Verified 72.4, LiveCodeBench v6 80.7, IFEval 95.0 [M]. Needs 16–22 GB at Q4 — **does not fit 12 GB VRAM fully**; needs offload or IQ3.
  - **Qwen3.6-35B-A3B (15–16 Apr 2026, Apache 2.0) — RECOMMENDED main model:** SWE-bench Verified **73.4** (3.5-35B: 70.0; 3.5-27B: 75.0), **Terminal-Bench 2.0 51.5** (3.5-35B: 40.5), **MCPMark 37.0** (3.5-35B: 27.0), LiveCodeBench v6 80.4, GPQA 86.0, AIME26 92.7 [M — model card]. On the exact target hardware (RTX 4070 12 GB, llama.cpp `--cpu-moe`, GGUF): **38.76 ± 0.82 tok/s vs Qwen3.5-35B-A3B 36.7 ± 1.4** — same speed, with agent-benchmark gains concentrated in tool-calling / multi-turn / frontend work (+27% Terminal-Bench, +43% QwenWebBench, +11% SWE-bench Pro; only +2% on single-question AIME/GPQA) [V — community measurement, 2 Sep 2026, `llama-bench tg128`, n=3]. Sources: https://www.alibabacloud.com/blog/qwen3-6-35b-a3b-agentic-coding-power-now-open-to-all_603043 · https://dev.to/kenimo49/qwen-36-vs-35-same-37-toks-on-rtx-4070-43-on-frontend-generation-3i0o
  - **Qwen3.5-9B — RECOMMENDED triage/router model:** BFCL-V4 **66.1**, TAU2-Bench 79.1 [M]; on RTX 4070 + Ollama/OpenClaw: **68 tok/s at 32K, 10.5 GB VRAM, perfect agentic-chat score (10.0) at 16K and 32K** [V — khaney64 Ollama model tests on RTX 4070, 2026-03-03]. Source: https://github.com/khaney64/ollama-model-tests/blob/HEAD/reports/recommendations-4070.md
- **Qwen3.8-27B and Qwen3.8-Flash-Next (Aug 2026) [M/C]:** Qwen3.8-27B (14 Aug 2026, Apache 2.0): dense 27B multimodal, native MTP head; best single-model MTP result in this research (see below). Needs ~16 GB at Q4 — tight/offload on 12 GB. Qwen3.8-Flash-Next (26 Aug 2026): 125B total / 6B active + 51B n-gram embedding + 4B MTP; llama.cpp `qwen4exp` support merged 27 Aug 2026 (PR #27742). Only viable on this rig via Strata + 64 GB RAM. Licence is **Qwen Community Licence 1.0, not Apache 2.0** — check commercial-use terms before shipping it in a product.

Other small-but-smart models on 12 GB (mixed [C/M]):

| Model | Fit on 4070 12 GB | Speed / agent evidence | Verdict |
|---|---|---|---|
| **Gemma 4 12B** (Google, Apache 2.0, Jun 2026) | Q6_K 10.84 GB, 8K ctx | ~35.5 tok/s est; Tau2 69.0% [M]; BB agent score 72.3 (2nd of 114 open models, Anchor) [C] | Good fallback / multimodal triage; independent Forge coding-agent runs mostly failed or looped — harness-dependent, verify before trusting for agents |
| **Gemma 4 26B-A4B** (25.2B/3.8B active) | 16–19 GB Ollama — does NOT fit 12 GB | Tau2 68.2% (vendor), LiveCodeBench 77.1 | Skip on 12 GB |
| **gpt-oss-20B** (OpenAI, Apache 2.0, MXFP4 only, 12.1 GB) | 11.2/12 GB + 2.3 GB RAM, MoE offload | Est ~78.5 tok/s on 4070 (±30% theoretical); 95 tok/s on 5060 Ti 16 GB at 64K [V]; **but on RTX 4070 + OpenClaw `/api/chat` at 16K/32K it stalled / returned empty — 0 structured tool calls** despite A-grade text scores [V — one 4070 test rig] | **Do not use as the OpenClaw agent brain.** Fine for chat/reasoning; verify tool calling in your own harness before any agent use |
| **LFM2.5-8B-A1B** (Liquid, May 2026, 8.3B/1.5B active, hybrid SSM+MoE) | Q4 ~7 GB | 178.5 tok/s on an 8 GB host (llama.cpp repo measurement) [C]; ~92 tok/s on Mac [C] | Fastest triage candidate on paper; but in one Forge agent test it sent its only tool call as plain text (2/150 calls) — **do not trust for tool calling without your own test** |
| **LFM2.5-24B-A2B** (Oct 2026, 24B/2.45B active) | Q4 14.5 GB — needs 16 GB GPU or IQ2/Q2 offload on 12 GB | 47–50 tok/s on M4 Mac 32 GB (4-bit) [C] | Interesting, not a 12 GB fit |
| **Qwen3-4B / Qwen3.5-4B** | Easily fits | BFCL-V4 50.3 (3.5-4B) — marginal; ≤2B unreliable [M] | Router only for trivial triage, not tool calling |
| **GLM-4.6/4.7-Flash, Kimi K2.6, DeepSeek-V4-Flash** | 100B+ MoE — RAM-gated | BFCL top open (GLM-4.6 72.38%) [M] | Only via FreeToken/Strata + big RAM; not for 32 GB |

**Reasoning-per-watt winner on 12 GB:** Qwen3.6-35B-A3B (3B active, ~39 tok/s, SWE 73.4 / Terminal 51.5). Best dense fallback that fully fits: Gemma 4 12B or Qwen3.5-9B. Best raw tok/s: LFM2.5-8B-A1B (1.5B active) — but tool-calling reliability is unproven.

### The FP4 trap — NVFP4/FP4 gives nothing on Ada