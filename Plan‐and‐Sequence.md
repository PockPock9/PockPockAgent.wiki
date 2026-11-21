# Plan-and-Sequence

A design for making PockPock Agent work well with small local models: a strong model plans in detail and breaks the work into many small sequential subtasks, and a small local model executes one subtask at a time. Designed 2026-11-17, from Kan's idea. Evidence tiers: ✅ benchmark / peer-reviewed, 🏭 vendor, 👥 community / practitioner.

Scope: PockPock Agent — Python FastAPI backend, Electron UI, local Ollama models, OpenClaw / NemoClaw modes, MCP servers, 40+ tools. Hardware in scope: **NVIDIA RTX 4070 12 GB VRAM, AMD Ryzen 7, 32 GB RAM, Windows with WSL2**.

This design builds on the other two R&D pages: [[Local AI Efficiency|Local-AI-Efficiency]] (model routing, `think: false`, prefix caching, the Qwen3.6-35B-A3B / Qwen3.5-9B model picks) and [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]] (progressive disclosure, hybrid retrieval, top 5–8 tools per turn). It does not replace either of them — it is the sequencing layer that sits on top of both.

**Validated live 2026-11-21** with qwen3.5:9b as planner and executor: four bugs fixed in PR #108 (5-step minimum → 2–15, wrong artifact tool pinned, task-folder checks, no read-then-write within a step); then 3 of 3 runs completed in 12–16 s. See [[R&D Research|R-and-D-Research]] → Validation.

**Implementation status:** PR #94 (plan-and-sequence execution — schema, verifier, runner, routing, gateway, OpenClaw subtask mode) is **merged** (main head `ba42e61`). PR #95 (agentic Phase 1: eval harness, skill memory, verifier) is open, not merged. P1 measured max step prompt **390 tokens** and max capsule **109 tokens** — see the P1 gate below.

## The problem, in numbers

A small local model fails when one turn asks it to do too much: hold the whole goal, pick from 40 tools, reason, and write valid JSON — all in one shot.

- **OpenClaw's system prompt is far too big for a small model.** PockPock's own validation (Nov 2026) measured a **~21K-token system prompt** in PockPock's OpenClaw mode — OpenClaw turns with qwen3.5:2b never completed (prompt eval alone ≈ 15 minutes on this VM). Independent research on standalone OpenClaw reports **11.5–17K tokens** (sources disagree). The exact figure varies by config; either way it is **far above Ollama's 4,096-token default context**, which silently truncates it.
- **Small models hallucinate tool calls.** Community verdict is consistent: 7–9B models produce format errors and hallucinated tool calls in multi-step agent work ("skip for agents"); 14B is marginal; the recommended local tier is dense 24–32B. (👥 OpenClaw research, Nov 2026.)
- **Tool overload compounds it.** With 40+ tools in context, tool-selection accuracy degrades (see [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]]: Anthropic reports degradation past 30–50 tools; Microsoft Research finds up to 85% degradation for some models).

The fix is not a bigger prompt or a bigger model. It is smaller turns: one clear task, a couple of tools, a short output, checked before the next step starts.

## The design

```
User request
  │  ① Planner (strong model) writes a validated plan:
  │     5–15 sequential subtasks, each with
  │     tools_allowed, a token/time budget, and a typed done-condition
  │  ② Executor (small local model) runs ONE subtask at a time
  │     — max 390 tokens per step (P1 measured 2026-11-17; target was ~1,500)
  │  ③ Code-first verifier checks the step against its done-condition
  │     — pass → next step; fail → retry (≤2×) or re-plan
  │  ④ State capsule (≤400 tokens, pointers not payloads) passes forward
  │     — file paths, IDs, short summaries; never the full history
  └─ ⑤ Done when the last subtask's done-condition passes
```

### The split that makes it work

| Role | Model | Why |
|---|---|---|
| **Planner** | Strong model — Qwen3.6-35B-A3B locally, or a cloud frontier model (Claude) where configured | If the planner is weak, the decomposition is wrong and no amount of good execution saves it. Planning is where the reasoning budget goes. |
| **Executor** | Small local model — Qwen3.5-9B, or qwen3.5:2b for the simplest steps | Each turn is easy by design: one clear task, a pinned tool subset, a short output. This is the model that was failing before, now given work it can actually do. |

This is the same split as the hybrid-brain idea (local hands, cloud brain), applied to planning: plan with the big model, execute with the small local one.

### The subtask schema

Every subtask in a plan carries:

- **goal** — one sentence, what this step achieves and nothing else.
- **tools_allowed** — the pinned subset for this step only (typically 1–3 tools), drawn from the Tool-RAG retriever, not the full 40-tool list.
- **budget** — a token and time budget for the step; exceeding it fails the step instead of burning the whole run.
- **done-condition (typed)** — a checkable condition, not prose. Types: `file_exists(path)`, `file_contains(path, pattern)`, `command_exit_0`, `value_equals(field, expected)`, `no_error`. The verifier runs the check in code; the model does not judge its own success.
- **inputs** — pointers into the state capsule (paths, IDs), not payloads.

A plan is **validated before execution**: every subtask's tools exist in the registry, every done-condition type is known, and the plan's steps form a single sequence with no dangling inputs. An invalid plan is rejected and re-planned, not executed.

### The verifier between steps

After each subtask, a code-first verifier runs the done-condition against the real state (files, command results, values) — not against the model's claim. Pass moves to the next step; fail retries the step (≤2× with the error fed back as grounded feedback), then triggers a re-plan of the remaining steps. This is what stops drift: a wrong step is caught at the step boundary instead of compounding through ten more steps.

### The state capsule

Only a ≤400-token capsule passes between steps: file paths, record IDs, and short summaries of what happened. Never the full history, never full file contents — send path + diff instead. This is the same discipline as the agent-loop hygiene in [[Local AI Efficiency|Local-AI-Efficiency]] (mask/trim first, summarise last, compact at 70–80% fill), applied per step instead of per session.

## Worked example — Canva invoices

Task: "Summarise my Canva invoices from Gmail and save the totals." (5 steps; the spec's worked example.)

1. **Find the invoices** — tools: `gmail_search` only. Done when: ≥1 invoice message ID recorded in the capsule.
2. **Extract the amounts** — tools: `read_message` only. Done when: a list of (date, amount) pairs exists, one per invoice.
3. **Add the totals** — tools: `calculator` / none (pure computation in the harness). Done when: total equals the sum of the extracted amounts.
4. **Write the summary file** — tools: `write_file` only. Done when: `summary.md` exists and contains the total.
5. **Verify** — tools: `read_file` only. Done when: the file's total matches the computed total from step 3.

Note what each step does *not* get: step 2 never sees the file tools, step 4 never sees Gmail. A step cannot wander into work it was not given.

## Token comparison — monolithic vs sequenced

**P1 measured (2026-11-17, `backend/scripts/plan_sequence_eval.md`): max step prompt 390 tokens over 30 steps, max capsule 109 tokens.** The ~1,500-token-per-step and ≤400-token-capsule figures were design targets; the measured numbers are 390 and 109. Token counts are the repo's `estimate_tokens` (~4 chars/token) estimates, not tokenizer counts.

| | Monolithic (one big turn) | Sequenced (one step at a time) |
|---|---|---|
| Prompt per model call | ~21K tokens (OpenClaw system prompt, PockPock's own measurement) + 40 tool schemas | max 390 tokens per step (P1 measured): short instruction + pinned 1–3 tool schemas + ≤400-token capsule (max measured 109) |
| What the small model must do per call | Hold the goal, pick from 40 tools, reason, write JSON | One clear task, 1–3 tools, short output |
| Failure surface | One bad call ruins the run; no checkpoint | A failed step is caught by the verifier and retried or re-planned |
| Cost of a long task | Full history re-sent every turn (quadratic re-prefill) | Capsule only; history never re-sent |

The saving is not just tokens — it is that each call is within what a 2B–9B model can actually do reliably.

## How it maps onto PockPock's services

| Design piece | PockPock piece | Notes |
|---|---|---|
| Planner | Planner service (:8771) | The planner already exists. It needs a stronger model behind it (Qwen3.6-35B-A3B, or cloud) and a plan-validation step before anything executes. |
| Router | Smart Router (gateway :8766) | Routes planning turns to the strong model and execution turns to the small model — routing *within* a task, not just between tasks. See [[Local AI Efficiency|Local-AI-Efficiency]] on model routing. |
| Tool retrieval | ToolRetriever (Tool-RAG Phases 1–4, PR #93, merged) | Supplies each step's pinned `tools_allowed` subset instead of the full schema list. Retrieval happens in the harness before the executor call. Phases 2–4 added permission/risk filtering, the `search_tools` escape hatch, and context compaction — but hydration and compaction are not yet verified in a live agent run (blocked by the planner-timeout bug). |
| Executor | Gateway executor | Runs one subtask at a time with only its pinned tools in context. |
| Verifier | Code-first verifier (`backend/projects/plan_sequence/verifier.py`) | Runs the typed done-condition checks in code between steps — no model, no separate service. (Not the Validator service on :8772: that service does workspace validation — compile/syntax checks — not done-condition checks.) |
| State capsule | Run store (:8773) | Only `create_agent_run` persists the run itself; step events and capsules are **not** persisted to the run store, so a sequenced run cannot resume from the last passing step. |
| OpenClaw mode | OpenClaw gateway (:18810) | **Demoted to tool provider.** OpenClaw no longer plans or sequences — it executes subtasks handed to it, with the small prompt and pinned tools of that step. This is what makes OpenClaw usable with small local models. |
| NemoClaw mode | NemoClaw sandbox (:18789) | Same as OpenClaw mode, inside the sandbox. |

## Routing for the RTX 4070

- **Planner:** Qwen3.6-35B-A3B (recommended main model, [[Local AI Efficiency|Local-AI-Efficiency]] Part 2) via llama-server with `--n-cpu-moe` — ~39 tok/s measured on a 4070 (👥 community, one rig). Planning is infrequent (once per task), so its cost is amortised across all the cheap execution steps. Cloud frontier model as an optional planner where configured.
- **Executor:** Qwen3.5-9B (recommended triage/router model) for most steps; qwen3.5:2b only for the simplest, most constrained steps. Both with `think: false` on tool-call turns (issue #86) — thinking traces must never eat the executor's output budget.
- **Verifier:** no model at all — code-first checks.

## Failure modes — honest list

| Failure mode | What happens | Mitigation |
|---|---|---|
| **Weak planner** | The decomposition is wrong — steps in the wrong order, a missing step, a step that cannot be done with the tools given. No execution quality saves it. | Planner is the strong model by rule, never the executor model. Validate the plan before executing; if validation fails, re-plan. |
| **Vague done-conditions** | A condition written as prose ("summary looks good") cannot be checked in code, so the verifier passes anything and drift returns. | Done-conditions are typed and code-checked; a plan with an uncheckable condition is invalid and rejected at validation. |
| **Verifier gaps** | The check passes but the step is actually wrong (e.g. file exists but contains garbage). | Done-conditions check content, not just existence (`file_contains`, value equality). Spot-check with the planner model on high-stakes steps. |
| **State capsule loss** | A detail the next step needs was summarised away, so the executor guesses or re-does work. | Capsule carries pointers (paths, IDs), not summaries of payloads; the executor re-reads the file it needs instead of trusting a summary. |
| **Planner latency / timeout** | The planner is the slowest call in the system — and PockPock's planner already times out at 111 seconds (issue draft F1). A plan that never arrives blocks the whole task. | This design does **not** fix the planner timeout; that is a PockPock bug to fix separately (see [[Critical Review|Critical-Review]]). Until it is fixed, cap plan size (5–15 steps) and treat planner timeout as a re-plan trigger, not a fatal error. |
| **Executor tool drift** | The executor calls a tool outside its pinned subset, or invents a tool that does not exist. | Pinned tools are enforced in the harness, not requested in the prompt — unlisted tools are not available to the call. Validate arguments with Pydantic/JSON Schema before running (see [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]]). |

## What this design does not fix

- **The planner 111-second timeout and the executor zero-tools bug.** (Both fixed since: zero-tools in 0.2.5, the timeout in PR #108.) Both are PockPock code bugs (see [[Critical Review|Critical-Review]]). Plan-and-sequence *depends* on the planner returning and on the executor receiving tools — it assumes those paths work. It does not repair them.
- **Model quality.** A 2B executor is still a 2B model. Sequencing makes its job easier; it does not make it smarter. Steps that genuinely need reasoning belong in the plan (planner) or in a bigger executor model, not forced onto the small one.

## Gated build sequence

| Gate | Build | Pass condition to proceed |
|---|---|---|
| **P0 — Schema + validation** | Subtask schema (goal, tools_allowed, budget, typed done-condition), plan validator, state capsule format. No model calls yet. | Invalid plans are rejected in unit tests; valid plans pass through unchanged. |
| **P1 — Measure the targets** | Run the sequenced path on PockPock's own task suite with real requests; measure prompt tokens per step, step success rate, and end-to-end task success vs the monolithic path. | **Measured 2026-11-17** (`backend/scripts/plan_sequence_eval.md`): max step prompt **390 tokens** over 30 steps (target ~1,500), max capsule **109 tokens** (cap 400); step success 30/30 with the scripted fake model (harness only, not model performance). Live run with real qwen3.5:2b was not measured — it exceeded the 120 s budget. |
| **P2 — Verifier + retry** | Code-first verifier, retry ≤2× with grounded error feedback, re-plan trigger on repeated failure. | A deliberately wrong step is caught at its boundary in tests; the run recovers instead of compounding. |
| **P3 — Router wiring** | Smart Router sends planning turns to the strong model and execution turns to the small model; Tool-RAG retriever supplies each step's pinned tools. | End-to-end tasks complete on the RTX 4070 with the Qwen3.6 planner / Qwen3.5-9B executor split. |
| **P4 — OpenClaw as tool provider** | OpenClaw mode executes subtasks handed to it, with the step's small prompt and pinned tools. | OpenClaw completes multi-step tasks with qwen3.5:2b/9B that previously never completed (the ~21K-prompt failure case). |

## Open decisions

- **Planner model:** Qwen3.6-35B-A3B locally, or cloud frontier (Claude) as the default planner? Local keeps everything on-device; cloud plans better. Decide after P1 measurements.
- **Step count:** 5–15 steps is the design range. Fewer steps means each step is harder for the executor; more steps means more planner overhead and more verifier round-trips. Measure where the sweet spot sits.
- **Re-plan scope:** on failure, re-plan only the remaining steps, or the whole task? Remaining-steps is cheaper; whole-task is safer when the failure reveals the plan itself was wrong.
- **Capsule size:** ≤400 tokens is the design cap. If real tasks need more, raise the cap deliberately with measurements, not by letting it drift.

## Sources and grounding

- OpenClaw system-prompt size and small-model limits: OpenClaw research, Nov 2026 (standalone OpenClaw 11.5–17K tokens, sources disagree; Ollama 4,096 default truncates it; 7–9B "skip for agents", dense 24–32B recommended).
- ~21K-token prompt in PockPock's OpenClaw mode: PockPock's own smaller-model validation, Nov 2026 (qwen3.5:2b turns never completed, ~15 min prompt eval).
- Model picks (Qwen3.6-35B-A3B main, Qwen3.5-9B triage/router): [[Local AI Efficiency|Local-AI-Efficiency]] Part 2.
- Tool retrieval, pinned subsets, validation, retry discipline: [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]].
- Planner 111s timeout, executor zero-tools bug: PockPock file-work test, Nov 2026 (issue drafts F1, and #92); see [[Critical Review|Critical-Review]].
- Planner/executor separation precedent: Microsoft Magentic-One (orchestrator + specialists, Task/Progress Ledgers), cited in [[Tool-RAG for Tool Calling|Tool-RAG-for-Tool-Calling]].