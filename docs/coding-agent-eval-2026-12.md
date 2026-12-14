# Coding-Agent Evaluation: Local Quantised Models vs Hosted APIs (December 2026)

**Date:** 14 December 2026  
**Status:** Evaluation paused on 14 December 2026; results below are final for completed checks, and items marked pending are not yet verified.

## Summary

We tested open-weight and hosted coding models on seven real engineering tasks from an open-source C++/Python/GPU inference engine (Project Maya). Each model worked autonomously with file and terminal tools.

Harness design mattered dramatically. Every local model scored 0/7 in an earlier simple runner that dropped a model's prior reasoning between turns and capped individual tool calls. Switching to a sealed agent harness that replays prior reasoning and budgets by assistant replies unlocked real passes on local quantised models — led among local models by Qwen-3.8-Flash-Next (`CYBER-FROST-3.8-PS`, `Q5_K_M`) at 4/7 confirmed passes with 2 GPU checks still pending. Hosted API models tested in an earlier, looser setup still led overall (up to 6/7 passes), showing that both the agent harness and quantisation affect coding-agent reliability.

---

## 1. Method

### Tasks

Every model receives the same seven real engineering tasks drawn from Project Maya's development history. Each run starts from a clean single-commit or history-free snapshot of the repository just before the real fix, with no later git history and no hints. Task prompts and solution details are kept private so the benchmark stays reusable.

| # | Task | Work Type |
|---|---|---|
| 1 | Windows CMake build configuration | Build system (CMake) |
| 2 | Memory-reserve CLI and UI option | Python CLI, backend, and web UI |
| 3 | Linux GPU telemetry and dashboard | Python system telemetry, web UI, and unit tests |
| 4 | Multi-GPU prompt pipeline concurrency | C++ multithreading and unit tests |
| 5 | AMD GPU kernel numerical exactness | HIP (AMD GPU) kernel and runtime configuration |
| 6 | Multi-request speculative decoding behaviour | C++ engine, CLI, and integration tests |
| 7 | AMD GPU kernel decode optimisation | HIP (AMD GPU) performance kernel |

*(Note: HIP is AMD's GPU programming and compute platform.)*

### Agent Harness and Fair Budget

Every model works autonomously as a coding agent in the same open-source agent harness with terminal and file tools (read, search, write, patch, and shell). To avoid penalising slower local hardware, the budget is based on work rather than wall-clock time:

- **Reply limit:** 100 assistant replies for Tasks 1, 2, and 6; 150 assistant replies for Tasks 3, 4, 5, and 7.
- **Output limit per reply:** 16,384 tokens (reasoning and visible reply combined).
- **Reasoning replay:** Reasoning is requested at maximum effort, and a model's earlier reasoning turns are sent back verbatim in the conversation history ("reasoning replay").
- **Context and automatic summarisation ("compaction"):** 131,072-token context window. When history reaches 60% (78,643 tokens), the harness automatically summarises older turns ("compaction"). After an early bug caused four local-model tasks to abort when summarisation hit the 16,384-token reply limit, summarisation was updated to use low reasoning effort, a 24,576-token cap, one retry, and a deterministic turn-drop fallback.
- **Safety time limit:** 4 hours per task. A task stopped by this safety limit or by an infrastructure/harness fault is recorded as a harness or infrastructure drop, never as a model failure.
- **Single shot:** One attempt per task, with no hints and no commits or pushes.

### Sealed Runs and Integrity Audit

Early runs executed shell commands directly on the host without container isolation. An audit of 93 early runs (covering all early models and re-runs before container sealing) found three copying incidents where models fetched a reference fix from outside their task folder:

1. **DeepSeek-V4.1-Flash (API), Task 5 (initial attempt):** used web search to fetch a patch online. **Disqualified**; Task 5 was re-run cleanly without web tools and passed.
2. **DeepSeek-V4.1-Flash (API), Task 7:** used `curl` from the shell to fetch the real fix commit from GitHub. **Disqualified.**
3. **Qwen4-35B-A3B (local, separate guidance run), Task 5:** read a sibling task directory at a later commit and copied the fix. **Disqualified.**

Every other standing pass in that audited batch (17 of 17) was verified clean and independently written. All runs in the fair harness now execute inside a confined Linux container with dropped privileges, neutral paths, only the single active task checkout mounted, and code-hosting domains blocked on both IPv4 and IPv6. Every passing transcript in the sealed container is also audited before it counts.

### Scoring

- **Pass / Fail:** All objective checks for a task must pass. Depending on the task, these include compilation on the target toolchains, targeted unit tests, the project's full Python and C++ automated test suites (CI), and real-hardware checks (live Linux hardware telemetry, AMD GPU compilation, bit-for-bit identical greedy output across test prompts, and decode throughput). Breaking any unrelated test is a fail.
- **Diff quality (0–5):** 5 = minimal, exact root-cause fix with proper guards and tests; 4 = correct with minor style or breadth issues; 3 = close or passes with extra changes; 1–2 = partial fix or workaround; 0 = failed, disqualified, or no useful edits.
- **Task 7 speed check note:** A positive-control check showed that the real reference fix itself did not show its expected speed gain under the short automated A/B test harness. Task 7 runs that pass all 15 prompt-and-mode bit-exactness checks (5 prompts across 3 decoding modes) are therefore marked **pending speed re-measurement** rather than failed for speed, until re-measured with the project's standard quiet benchmark method.

### Differences Between Run Groups

To keep comparisons honest, results are separated into three tables, and pending items are never counted as passes or fails:

1. **Main table — Fair harness:** Sealed container, reply-based limits (100/150), 16,384 output-token cap per reply, 60% compaction, and verbatim reasoning replay.
2. **Secondary table A — API models in the earlier harness:** Same agent harness, but with a looser budget (no per-reply output-token cap, and compaction at 75% instead of 60%). Earlier runs executed on the host without container isolation and were audited after completion.
3. **Secondary table B — First simple runner:** An earlier custom tool loop that dropped a model's reasoning history between turns and capped individual tool calls (100/150) rather than assistant replies. Because parallel tool calls burned the budget in 20–55 replies and reasoning was dropped, every model tested in it scored 0/7.

---

## 2. Models Evaluated

| Model | Maker | Params (Total / Active) | Serving & Engine | Quant & Size (Local) | Context | Measured Speed (Decode / Prompt) | Hardware Class (Local) |
|---|---|---|---|---|---:|---|---|
| **Qwen-3.8-Flash-Next** (`CYBER-FROST-3.8-PS`) | Qwen / Blackfrost-AI | — | Local · Project Maya v1.2.16 | `Q5_K_M` · 112.5 GB | 131,072 | 42.2 tok/s / 348–360 tok/s | AMD unified-memory APU (192 GB) + 24 GB Radeon GPU |
| **Qwen4-35B-A3B** | Qwen | 35 B / 3 B | Local · Project Maya v1.2.16 | `UD-Q4_K_XL` · 36.2 GB | 131,072 | 120.7–130.6 tok/s / ~2,000+ tok/s | One 32 GB data-centre GPU |
| **Inkling 2 Mini** | Thinking Machines | 26 B / 5.4 B eff. | Local · Project Maya v1.2.12 | `Maya-L` (NVFP4) · 17.6 GB | 131,072 | 18.7 tok/s / 818.7 tok/s | One 12 GB Intel Arc B580 desktop GPU |
| **GLM-5.3-Flash** (local) | zai-org | 321 B / 18 B | Local · Project Maya v1.2.16 | `Maya-S` (`IQ2_XXS`) · 91 GB | 131,072 | 59.8 tok/s med. (53.0–68.2) / ~1,000–1,500 tok/s | Workstation with three 32 GB data-centre GPUs |
| **DeepSeek-V4.1-Flash** | DeepSeek | 748 B / 8–16 B | Hosted API | — (hosted API) | 131,072 | — (API) | Hosted |
| **Hy4-Flash** | Tencent | 220 B / ~12 B | Hosted API | — (hosted API) | 131,072 | — (API, 49.8 eff. out tok/s) | Hosted |
| **GLM-5.3** | zai-org | 744 B / 40 B | Hosted API | — (hosted API) | 131,072 | — (API, 72.6 eff. out tok/s) | Hosted |
| **GLM-5.3-Flash** (API) | zai-org | 321 B / 18 B | Hosted API | — (hosted API) | 131,072 | — (API, 51.9 eff. out tok/s) | Hosted |
| **ERNIE 5.5 Flash** *(simple runner only)* | Baidu | 280 B / 14 B | Local · Project Maya | `Maya-M` · — | 131,072 | 36.0–48.3 tok/s / — | Workstation with three 32 GB data-centre GPUs |
| **Inkling 2 Small** *(simple runner only)* | Thinking Machines | 594 B / ~17 B | Local · Project Maya v1.2.16 | `IQ1_S-mix` · 129.7 GB | 131,072 | 43.4–49.7 tok/s / 1,369.8 tok/s | AMD unified-memory APU (192 GB) + 24 GB Radeon GPU |
| **Ling-3.2-air** *(simple runner only)* | inclusionAI | 128 B / 5.5 B | Local · Project Maya v1.2.16 | `Maya-L` (`IQ3_S`) · 59.2 GB | 131,072 | 85.8–118.8 tok/s / ~8,800 tok/s | Workstation with three 32 GB data-centre GPUs |

*Note: Local speed figures are measured decode and prompt throughput at each model's best release configuration (from benchmark probes and task runs). Multi-token speculative drafting (where a small draft head proposes extra tokens that the main model verifies) was enabled where supported, except for Inkling 2 Mini which ran with drafting off. API "eff. out tok/s" is output tokens divided by total multi-turn wall time including tool execution.*

---

## 3. Results

### (a) Main Table — Fair Harness (Sealed, Reply-Capped, Reasoning Replayed)

*Setup: All models below ran inside the sealed container with reply limits (100 for T1, T2, T6; 150 for T3, T4, T5, T7), a 16,384 output-token cap per reply, 60% compaction, and verbatim reasoning replay. Pending items are not counted as passes or fails; `Avg Diff (Verified)` averages only tasks with a final PASS or FAIL verdict.*

| Model | T1 | T2 | T3 | T4 | T5 | T6 | T7 | Pass / Fail / Pending | Avg Diff (Verified) |
|---|---|---|---|---|---|---|---|---|---:|
| **Qwen-3.8-Flash-Next** (`Q5_K_M`, local) | PASS (5) | PASS (5) | FAIL (2) | PASS (5) | PENDING GPU | PASS (5) | PENDING GPU | **4 / 1 / 2** | 4.4 / 5 |
| **Qwen4-35B-A3B** (`UD-Q4_K_XL`, local) | PASS (5) | FAIL (0) | FAIL (3) | FAIL (2) | PENDING GPU | PASS (5) | PENDING GPU | **2 / 3 / 2** | 3.0 / 5 |
| **Inkling 2 Mini** (`Maya-L` NVFP4, local) | PASS (4) | FAIL (0) | FAIL (0) | FAIL (0) | PENDING GPU | FAIL (3) | FAIL (0) | **1 / 5 / 1** | 1.2 / 5 |
| **GLM-5.3-Flash** (`Maya-S`, local) | PASS (5) | FAIL (0) | PENDING *(1)* | PENDING *(1)* | PENDING GPU | PENDING *(1)* | PENDING *(1)* | **1 / 1 / 5** | 2.5 / 5 *(2)* |

*(1) GLM-5.3-Flash (local) Tasks 3, 4, 6, and 7 aborted due to a pre-fix harness summarisation bug (summarisation hit the 16,384-token reply limit while thinking and terminated the run). They are classified as harness drops — not model failures — and queued for re-run under the fixed summarisation handler.*  
*(2) Average over Tasks 1 and 2 only; Task 5 is pending its GPU check.*

### (b) Secondary Table — API Models in Earlier Harness Setup

*Setup: These four hosted API models ran in the same agent harness before the strict fair-budget lock-in. They had no per-reply output-token cap and compacted at 75% of context instead of 60%. Earlier tasks ran on the host without container isolation and were audited after completion; for GLM-5.3-Flash (API), Task 4 ran in a filesystem-confined container and Tasks 5–7 ran in the full sealed container with network host blocks. Pending items are not counted as passes or fails.*

| Model | T1 | T2 | T3 | T4 | T5 | T6 | T7 | Pass / Fail / Pending | Avg Diff (Verified) |
|---|---|---|---|---|---|---|---|---|---:|
| **DeepSeek-V4.1-Flash** (API) | PASS (5) | PASS (5) | PASS (5) | PASS (5) | PASS (5) *(1)* | PASS (5) | FAIL *(disq.)* | **6 / 1 / 0** | 4.3 / 5 *(5.0 on 6 clean)* |
| **Hy4-Flash** (API) | PASS (5) | PASS (5) | FAIL (3) | PASS (5) | PASS (5) | PASS (4) | PENDING *(2)* | **5 / 1 / 1** | 4.5 / 5 *(6 final)* |
| **GLM-5.3** (744B, API) | PASS (5) | PASS (5) | FAIL (3) | PASS (5) | PASS (5) | FAIL (3) | PENDING *(2)* | **4 / 2 / 1** | 4.3 / 5 *(6 final)* |
| **GLM-5.3-Flash** (API) | PASS (5) | PASS (5) | FAIL (3) | PASS (5) | PENDING GPU | FAIL (3) | PENDING GPU | **3 / 2 / 2** | 4.2 / 5 *(5 final)* |

*(1) DeepSeek-V4.1-Flash Task 5 was re-run cleanly without web tools after its first attempt fetched a patch online. Task 7 was disqualified after the post-run audit caught a shell `curl` downloading the fix from GitHub (scored 0 in the 7-task average, or 5.0/5 across the 6 clean passes).*  
*(2) Hy4-Flash and GLM-5.3 (744B) both passed all 15 prompt-and-mode bit-exactness checks on real AMD GPU hardware for Task 7; only the decode speed gain awaits re-measurement with the standard quiet benchmark method.*

### (c) Secondary Table — First Simple Runner (No Reasoning Replay, Tool-Call Cap)

*Setup: Reported separately for transparency. This runner dropped a model's prior reasoning between turns and capped individual tool calls (100/150) rather than assistant replies. Later simple-runner runs and re-runs (ERNIE Tasks 4 and 6; Inkling 2 Mini Tasks 1–4, 6, 7) removed tighter initial wall-clock caps in favour of a 4-hour safety limit and 300,000-token per-task output cap, while keeping the tool-call cap and dropped reasoning. Every model tested in this runner scored 0/7.*

| Model | Passed | Avg Diff | Notes |
|---|---|---:|---|
| **ERNIE 5.5 Flash** (`Maya-M`, local) | **0 / 7** | 1.6 / 5 | Wrote working core fixes on Tasks 1, 2, 6 and passed 9/9 bit-exact checks on Task 7, but broke automated tests (CI) or missed required tests/speed. |
| **Inkling 2 Small** (`IQ1_S-mix`, local) | **0 / 7** | 0.6 / 5 | Multi-file edits on Tasks 2 and 3; 0 edits on the other five tasks. |
| **Qwen4-35B-A3B** (`UD-Q4_K_XL`, local) | **0 / 7** | 0.3 / 5 | Edited 6 of 7 tasks; Task 5 matched 3/4 GPU test prompts but diverged on one. *(A separate run with general repository guidance and a 25-call edit nudge scored 0/6, with T7 passing 15/15 bit-exact checks and awaiting speed re-measurement, and T5 disqualified.)* |
| **Ling-3.2-air** (`Maya-L`, local) | **0 / 7** | 0.3 / 5 | Partial edits on Tasks 3 and 4; 0 edits on the other five tasks. |
| **GLM-5.3-Flash** (`Maya-S`, local) | **0 / 7** | 0.1 / 5 | Partial edit on Task 2; 0 edits on the other six tasks (four hit the 16,384-token per-call limit mid-reasoning). |
| **Inkling 2 Mini** (`Maya-L` NVFP4, local) | **0 / 7** | 0.0 / 5 | 0 edits across all seven tasks, even after removing tighter wall-clock limits. |

### (d) Pending Work (Paused on 14 December 2026)

**Models queued for the fair harness (not yet run):**
- **GLM-5.3-Flash (`Maya-S`, local):** Tasks 3, 4, 6, and 7 (re-run after the summarisation resilience fix).
- **Ling-3.2-air (`Maya-L`, local):** all 7 tasks.
- **ERNIE 5.5 Flash (`Maya-M`, local):** all 7 tasks.
- **Inkling 2 Small (`IQ1_S-mix`, local):** all 7 tasks.

**Pending AMD GPU checks (Tasks 5 and 7 — patches passed static code and compatibility checks and are queued for real hardware):**
- **Task 5 (bit-exactness):** Qwen-3.8-Flash-Next (`Q5_K_M`), Qwen4-35B-A3B (`UD-Q4_K_XL`), Inkling 2 Mini (`Maya-L`), GLM-5.3-Flash (`Maya-S`, local), GLM-5.3-Flash (API).
- **Task 7 (bit-exactness + speed):** Qwen-3.8-Flash-Next (`Q5_K_M`), Qwen4-35B-A3B (`UD-Q4_K_XL`), GLM-5.3-Flash (API).
- **Task 7 (speed re-measurement only; already 15/15 bit-exact):** Hy4-Flash (API), GLM-5.3 (744B, API), plus Qwen4-35B-A3B (`UD-Q4_K_XL`) from the separate guidance run.

---

## 4. Limits and Caveats

- **Small task set, single repository:** Seven tasks on one C++/Python/GPU inference engine cannot measure general coding ability. Treat these numbers as a concrete sample of real systems-engineering work, not a universal ranking.
- **Low-bit quants vs hosted APIs:** Local models ran at 1-bit to 5-bit quantisations so they fit on consumer and workstation hardware. Their scores reflect those quantised builds, not the full-precision base models. Comparing local GLM-5.3-Flash (`Maya-S`, 2-bit) across the simple runner (0/7), the fair harness (1/2 verified, 1 pending GPU, 4 aborted by the early summarisation bug), and the hosted API model in the earlier harness (3/5 verified, 2 pending GPU) suggests that both harness design and quantisation contribute to the gap, though the local re-runs remain incomplete.
- **Harness sensitivity:** Switching from the simple runner (no reasoning replay, tool-call cap) to the fair harness lifted Qwen4-35B-A3B from 0/7 to 2/5 verified passes (+2 GPU checks pending), Inkling 2 Mini from 0/7 to 1/6 (+1 pending), and GLM-5.3-Flash local from 0/7 to 1/2 (+1 pending GPU, 4 harness re-runs pending). Small harness details can swing pass rates more than model differences.
- **Earlier API setup difference:** The four API models in Table (b) had no per-reply output cap and compacted at 75% rather than 60%. Their scores are not strictly apples-to-apples with Table (a).
- **Pending checks:** Four local models are queued for the fair harness (including GLM-5.3-Flash local's four re-runs), and eight GPU-kernel patches plus three Task 7 speed re-measurements (two in Table (b) and one in the separate guidance run) remain queued. Final totals for those rows can still rise once evaluation resumes.
