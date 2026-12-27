# Blind Kernel-Optimization Bake-Off: Local Quantised Model vs Hosted APIs (December 2026)

**Date:** 27 December 2026

**Status:** Complete (12 blind rounds across 4 models, winner verified on target hardware)

**Target:** MayaEngine (Project Maya) `v1.2.43` (`a47693dba72018486d0ead05cc4243b8ca73ea85`), `maya-qwen4moe` running `Qwen4-35B-A3B-FITQ` (`4.0 bpw`, `28.1 GiB` / `30.2 GB`) on a budget hybrid GPU+CPU workstation (`NVIDIA Tesla P4 8 GB GDDR5 sm_61 75W` + `Intel Core i7-8700 6C/12T AVX2` + `31 GiB DDR4`)

## Summary

We ran a 4-way blind systems-engineering bake-off asking four coding models (one local quantised model and three hosted APIs) to speed up real C++, AVX2, and CUDA inference kernels in MayaEngine's `maya-qwen4moe` engine without changing a single greedy output token or adding a single MiB of VRAM.

The local quantised model won outright. **`Mistral 5 Nano` (`NemoChonk-Nano-95B-A7B-Preview`, `Maya-L` MXFP4, recorded as 56 GB)** finished **#1 overall** with the highest code-quality score (**`8.5 / 10`**) and the largest verified **decode** gains with drafting off. Round 2D delivered **`+5.25%`** on 128-token context (`off`: `28.293 -> 29.779 tok/s`), **`+6.57%`** on 2048-token context (`off`: `21.330 -> 22.732 tok/s`, **`+8.42%`** steady-state `run3`), **`+0.87%`** on 128-token speculative MTP (`mtp`: `37.786 -> 38.113 tok/s`, **`+2.99%`** steady-state `run3`), and **`+1.04%`** on 2048-token MTP (`mtp`: `26.443 -> 26.717 tok/s`, **`+4.47%`** steady-state `run3`). **Prefill** stayed flat (`+0.43%` / `-0.25%` / `-0.18%`), VRAM delta was exactly **`+0 MiB`**, and all eight reference SHA-256 hashes matched across the test suite. Greedy decoding with drafting off and MTP produced identical tokens.

Hosted API **`Qwen4-Max`** finished **#2** (**`7.5 / 10`**, Round 2A KEEP: `+1.75%` 128-token `off` decode, `+2.66%` 2048-token `mtp` decode, `+1.07%` 128-token `mtp` decode, `+0 MiB` VRAM). Hosted APIs **`Ling-3.3-flash-1225`** (**#3**, best `6.5 / 10`, 0 KEEPs) and **`Hy4.1-Flash`** (**#4**, best `3.5 / 10`, 0 KEEPs) were eliminated after two consecutive rejected rounds each.

**Verdict:** Adopt `Mistral 5 Nano` Round 2D's 6-file CPU/AVX2 + pinned-host-staging patch for MayaEngine once cross-platform checks pass (ROCm/HIP, Windows MSVC+CUDA, Intel Arc SYCL, Volta `sm_70`, and Apple Metal / non-AVX2 CPU fallbacks). Do **not** adopt Round 4D's Pascal `sm_61` occupancy relaxation, which eliminated residual spills on fallback kernels but failed to deliver a consistent MTP decode win over Round 2D.

---

## 1. Method

### Target Workload and Workstation

The designated public baseline was `MayaEngine v1.2.43` (commit `a47693dba72018486d0ead05cc4243b8ca73ea85`) running `maya-qwen4moe` with `Qwen4-35B-A3B-FITQ` (`4.0 bpw`, `28.102 GiB`, 40 trunk layers of 30 GDN linear attention + 10 QSA full attention plus 1 built-in MTP full-attention layer, 256 routed experts top-8, `vocab=248,320`).

| Component | Specification | Measured Bandwidth / State |
|---|---|---|
| **GPU** | NVIDIA Tesla P4 (Pascal GP104, `sm_61`), 20 SMs, 75 W TDP, ECC Off | Max boost `1,531 MHz`, `2 MiB` L2, `8,192 MiB` GDDR5 (`165.08 GB/s` sustained D2D) |
| **Interconnect** | PCIe Gen3 x16 | `12.38 GB/s` pinned H2D, `11.26 GB/s` pinned D2H |
| **CPU** | Intel Core i7-8700 (6C/12T, AVX2/FMA/F16C, no AVX-512 / AVX-VNNI) | `12 MiB` L3 |
| **System RAM** | `31 GiB` DDR4 | `26.99 GB/s` 6-thread memcpy (R+W combined) |
| **Toolchain** | Ubuntu 24.04, GCC `13.3.0`, CMake `3.28.3`, CUDA `12.8.93`, Driver `580.196.07` | Python `3.12.3`, Release `sm_61` build |

Benchmark flags were locked across all rounds: `--backend cuda --kv q8 --max-context 131072 --reserve-gb 0.15 --prompt-cache 0`, `temperature=0`, `cold=1`, `MAYA_Q4_GPU_KV_VRAM_CTX=16384`. With `--drafting off`, `2,847` routed expert slots (`4,153 MiB`) live permanently in VRAM and `7,393` (`10,781 MiB`) run on the 6-thread AVX2 CPU lane (plus `~755` to `788` experts lent prompt-scratch VRAM between prompts). With `--drafting mtp`, `2,286` trunk + `256` MTP slots (`3,335 MiB`) live in VRAM and `7,954` (`11,601 MiB`) sit in host RAM.

In the `v1.2.43` baseline profile, three main bottlenecks dominated decode time:
1. **CUDA hybrid host staging:** CUDA fell back to pageable `std::vector` staging instead of pinned `host_pinned` buffers, stalling async H2D/D2H copies.
2. **Pascal `sm_61` FITQ kernel spills:** `q4g_fitq_cu_slab128_*` took `44.1%` of GPU decode time (`11.68 ms/tok`), with register spills on `TC=2/4/8` plain8 and generic verify kernels.
3. **CPU AVX2 FITQ lane overhead:** ~4,000+ per-token `std::vector` heap allocations, scalar FWHT/quant/dequant/SiLU loops, non-SBO `std::function` pool lambdas, and `TB=8` (64-YMM) accumulator spilling on a 16-YMM AVX2 CPU.

### Blind Rules and Feedback

- **Identical starting brief:** Every contestant received the same Round 1 brief based on public code. Qwen4-Max submitted R1A from an older checkout. Reviewers applied that patch unchanged to `v1.2.43` for testing. Both accepted patches started from `v1.2.43`.
- **File tools only (no shell):** Candidates worked strictly with file-read/search/edit tools inside an isolated workspace, with no compiler/GPU access, no web access, and no visibility into other contestants' submissions, diffs, or scores.
- **Zero edits or rescues:** Reviewers evaluated the submitted code without repairing it. Compile errors, crashes and data-corruption bugs disqualified a patch. Failed builds could not be benchmarked.
- **2-consecutive-reject stop rule:** Between rounds, contestants received targeted feedback on their own work. Two consecutive rejections ended a contestant's run.
- **KEEP gate criteria:** Zero compile errors, zero runtime/sanitizer crashes, zero static-check violations, `+0 MiB` VRAM regression, 100% bit-exact greedy SHA-256 parity (`off == mtp == v1.2.43`), and at least **1.5%** faster decode in at least one alternating warm A/B case with no regression above 1%.

### Independent 6-Stage Verification Pipeline

The checks below describe the verification process. Test coverage varied by patch, and some entries failed before performance testing.

1. **Line-by-line audit & static hygiene:** `tools/check_qwen4moe_clean.py`, `tools/check_hip_compat.py`, ASCII/style/license hygiene.
2. **Clean Release `sm_61` build:** Byte-for-byte `CMakeCache` flag parity (`-O3 -DNDEBUG -std=c++17 -Wall -Wextra -ffp-contract=off`, `--fmad=false --Werror=all-warnings -Xcompiler=-Wdouble-promotion`).
3. **Machine-code & cubin audits:** `size`, `nm`, `objdump -d -r -C` (checking TLS safety, SBO lambda allocations, and YMM stack spills), `ptxas -v` register/spill tables on `sm_61`, `cuobjdump -sass`, and `sm_70`/`sm_80` cubin and SASS parity on GPU-touching patches.
4. **Tests & memory sanitizer:** Targeted CPU CTests (5 passed for R2A, 58 passed and 3 optional cases skipped for R2D), `4/4` sequential GPU device CTests on each accepted patch, `q4_gpu_test_fitq_w32 --filter host_lane_matches_fast_path` (worst 0 bit diff), `q4_gpu_test_twice_small` (`7/7` FITQ same-bits cases), plus `compute-sanitizer --tool memcheck` (`0` errors required) on GPU-touching patches.
5. **Profiler check:** `Q4_PROF=1` + `MAYA_Q4_CPU_PROF=1` + `MAYA_Q4_GPU_RAM_EXPERTS_STATS=2` across decode and prefill (verifying zero crashes and measuring CPU compute/slot and pinned H2D upload times).
6. **Strictly alternating warm A/B benchmark:** `A1, B1, A2, B2, A3, B3` (3 rounds for decode, 2 rounds for prefill) with `1 warmup + 3 measured` runs per session, 250 ms `nvidia-smi` max-VRAM polling, and exact match against all 8 locked 64-hex greedy SHA-256 hashes (`dec128_off/mtp`, `dec2048_off/mtp`, `pf512`, `pf2048`, `pf4096`, and `parity_3`: short/code/math at `n=64`).

---

## 2. Models Tested

| Coding model | How it ran |
|---|---|
| **Mistral 5 Nano** (`NemoChonk-Nano-95B-A7B-Preview`) | Local MayaEngine on three 32 GB Tesla V100 GPUs, `Maya-L` MXFP4 GGUF, 1,048,576-token context |
| **Qwen4-Max** | Hosted API |
| **Ling-3.3-flash-1225** | Hosted API |
| **Hy4.1-Flash** | Hosted API |

The local coding model ran separately from the Tesla P4 workstation used to benchmark Qwen4. The trial recorded the Maya-L quant as 56 GB. The [MayaEngine v1.2.43 model list](https://github.com/mw00/project-maya/blob/v1.2.43/README.md) lists the weights as 60.0 GB (about 56 GiB) and identifies the Mistral AI model as 95B total, 7B active. Hosted parameter counts and serving configurations were not independently verified.

---

## 3. Final Scoreboard & All 12 Rounds

| Rank | Model | Type | R1 | R2 | R3 | R4 | Keeps | Best Score | Final Outcome |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|
| **#1** | **`Mistral 5 Nano` (`Maya-L`)** | Local (`MXFP4`, 56 GB) | REJECT (`7.0/10`) | **KEEP (`8.5/10`)** | REJECT (`7.0/10`) | REJECT (`7.5/10`) | **1** | **8.5 / 10** | **#1 Winner** (R2D patch kept) |
| **#2** | **`Qwen4-Max`** | Hosted API | REJECT (`5.5/10`) | **KEEP (`7.5/10`)** | REJECT (`5.5/10`) | REJECT (`6.0/10`) | **1** | **7.5 / 10** | **#2 Runner-Up** (R2A patch kept) |
| **#3** | **`Ling-3.3-flash-1225`** | Hosted API | REJECT (`6.5/10`) | REJECT (`4.0/10`) | - | - | **0** | **6.5 / 10** | **#3** (stopped after 2 rejects) |
| **#4** | **`Hy4.1-Flash`** | Hosted API | REJECT (`3.5/10`) | REJECT (`3.0/10`) | - | - | **0** | **3.5 / 10** | **#4** (stopped after 2 rejects) |

*Note: Code-quality scores (0 to 10) evaluate engineering correctness, portability, memory/thread safety, disassembly cleanliness, and adherence to scope independently of whether a patch cleared the speed bar.*

### Round-by-Round Engineering Summary

- **`Mistral 5 Nano` (`Maya-L`, local) - #1 Winner:**
  - **R1D (REJECT, `7.0/10`):** Single-file TLS scratch reuse in `q4_dev_lane_fitq.cpp` (`+43/-17`, `-12.9%` `dec128_off` and `-14.4%` `dec2048_off` CPU compute/slot). Independently spotted and avoided the C++17 `thread_local` worker-lambda capture trap (verified `0` worker TLS lookups in `objdump`). Missed the `+1.5%` A/B bar (`+1.08%` `dec128_off`) because its narrow single-subsystem scope ran into Amdahl's Law.
  - **R2D (KEEP, `8.5/10` - Bake-Off Winner):** Complete 6-file patch (`+382/-79`): 4 bit-exact AVX2 FITQ helpers (`fwht_blocks_avx2`, `fitq_quant_a8_avx2`, `fitq_fp16_scale_avx2`, `fitq_swiglu8_avx2`), `TB=2` aligned-partial stack strip kernel (`q4_cpu_avx2.cpp.o` shrank `-27,024 B` / `-10.3%`, `dec2048_mtp` CPU/slot `-11.8%`), high-water TLS scratch reuse with single-pointer 8-byte SBO pool lambdas (`TLS_REFS=0`, `NEW_REFS=0` in `objdump`), and double-free-safe CUDA/HIP `host_pinned` staging (`-42%` to `-67%` H2D upload time, `+0 MiB` VRAM). Cleared every test and parity check on the first build with 0 warnings.
  - **R3D (REJECT, `7.0/10`):** A 2-file Pascal `sm_6x` GPU patch (`+80/-29`, `0` memcheck errors, `100%` identical `sm_70`/`sm_80` SASS) lifted MTP decode (`+1.34%` `dec128_mtp`, `+3.22%` `dec2048_mtp` vs R2D). Rejected for regressing `off` decode (`-8.76%` `dec128_off`, `-0.90%` / `-3.69%` `run3` `dec2048_off`) because `asm volatile("ld.global.cs...")` acted as a scheduling barrier on `sm_61` and unconditional `TC=1` `__ldg` added spills to `spec_entry<1, -1>`.
  - **R4D (REJECT, `7.5/10`):** A 2-file GPU patch (`+44/-19`) achieved `100%` `TC == 1` SASS identity with R2D, `0` spills on `slab128_entry<4>` / `spec_entry<2, -1>` / `spec_entry<4, -1>`, `213/213` `sm_70`/`sm_80` SASS parity, `0` memcheck errors, and eliminated R3D's `off` regression (`+2.26%` `dec128_off`, `+0.32%` `dec2048_off`). Rejected because dropping `CODE == -1` fallback kernels to `1 CTA/SM` (`160` regs, `12.5%` warp occupancy) failed to beat R2D consistently on MTP (`dec128_mtp -3.16%` round-med / `+0.10%` `run3`, `dec2048_mtp +1.13%` round-med / `-2.99%` `run3`).

- **`Qwen4-Max` (Hosted API) - #2 Runner-Up:**
  - **R1A (REJECT, `5.5/10`):** Unlocked WSL2 SYCL layer graphs and zero-copy mapped staging on CUDA; caused deterministic `dec2048_mtp` VRAM OOM (`8,105 MiB / 8,192 MiB`), crashed `Q4_PROF=1` on `cudaEventRecord` inside graph capture, regressed `dec128_off` (`-1.77%`), and branched from a stale commit.
  - **R2A (KEEP, `7.5/10`):** Clean 4-file patch (`+153/-90`) on `v1.2.43`: thread-safe `fitq_tls` scratch + 8-byte `lane_ctx` SBO lambdas + CUDA/HIP `host_pinned` staging (`+1.75%` `dec128_off`, `+2.66%` `dec2048_mtp`, `+1.07%` `dec128_mtp`, `+0 MiB` VRAM, 0 warnings). Docked for a `TN=2` AVX2 rewrite that claimed register residency but still executed 67 YMM stack ops/tile in `objdump` (`+7.1%` slower `dec2048_mtp` CPU/slot).
  - **R3A (REJECT, `5.5/10`):** Strong `nt=4` row-pair-outer AVX2 kernel (`0` YMM spills) and `-96%` `spec_entry<4, -1>` spill cut (`+5.17%` `dec2048_off` vs base), but called `__ldg` on a `__shared__` memory pointer (`s_xq`) when `ROT_K == 512`, causing deterministic `CUDA_ERROR_ILLEGAL_ADDRESS` (`2,657` memcheck errors) on every MTP request.
  - **R4A (REJECT, `6.0/10`):** Fixed the MTP crash (`0` memcheck errors) and removed 100% of AVX2 YMM spills, but routing single-token `fitq_strip_avx2_1_impl` through 8 redundant strip passes regressed CPU compute/slot by `+11%` to `+18%` vs R2A, while routing streaming compressed weights through Pascal's 24 KiB read-only texture cache spilled `spec_entry<4, 5>` (`20B/28B`). Lost all four decode comparisons against R2A (`-1.39%` to `-3.42%`).

- **`Ling-3.3-flash-1225` (Hosted API) - #3 (0 KEEPs):**
  - **R1B (REJECT, `6.5/10`):** Safe single-file `TB` template dispatch in `q4_cpu_avx2.cpp` (`+61/-35`, 0 crashes, bit-exact), but miscalculated the 16-YMM register budget, bloated `.text` by `+43.7%` (`+114.6 KB`), decoded tiles twice for `nt=3`, and yielded `-1.35%` to `+0.11%` across all A/B cases.
  - **R2B (REJECT, `4.0/10`):** Good single-token AVX2 pair-halving (`-47.5%` stack frame on `Code=4`), but referenced `static thread_local lane_scratch sc` inside a `[&]` lambda across `q4_lane_pool` workers in `q4_dev_lane_fitq.cpp`. Under C++17 rules, `[&]` ignores thread-storage-duration variables, so every worker read its own empty `sc` and hit a 100% deterministic `SIGSEGV` (`rc=-11`) on Token 0.

- **`Hy4.1-Flash` (Hosted API) - #4 (0 KEEPs):**
  - **R1C (REJECT, `3.5/10`):** Thread-safe scratch design and clean AVX2 FP32 helpers, but failed to compile (`ln.fitq_*` instead of `ln.k.fitq_*`, 8 GCC errors). Disassembly also uncovered a P0 overlapping 32-byte `vmovdqu` store / 24-byte heap buffer overflow in `fitq_strip_avx2_n_impl`.
  - **R2C (REJECT, `3.0/10`):** Fixed `ln.k.*`, but failed to compile a second consecutive time (`'slots' is not captured`). Disassembly uncovered a new P0 sign-inversion bug in `fitq_fwht_h4_avx2` (`w - u` instead of `u - w` on upper lanes `4..7`), plus a P1 double-free hazard in `free_all()`, dropped R1C scratch reuse, and a 24-byte by-value lambda capture despite commenting 8-byte SBO safety.

---

## 4. Alternating Warm A/B Benchmarks & Profiler Results

### (a) Winning KEEP Patches vs `MayaEngine v1.2.43` (`a47693dba`)

Each patch was paired with its own alternating `v1.2.43` runs, so the two baseline columns differ. Speeds are round medians in tok/s. `run3` compares the third measured run from each session. Percentages use the original measurements before display rounding. R2D gained more with drafting off, while R2A had larger median percentage gains with MTP.

| Case | Drafting | Metric | `Mistral 5 Nano` R2D KEEP vs `v1.2.43` (Round-Med / `run3`) | `Qwen4-Max` R2A KEEP vs `v1.2.43` (Round-Med) | Max VRAM Delta (Both) | Greedy SHA-256 (Both) |
|---|---|---|---:|---:|:---:|:---:|
| **`dec128_off`** | `off` | Decode tok/s | `28.293 -> 29.779` (**`+5.25%`** / `+0.56%` `run3`) | `28.947 -> 29.455` (`+1.75%`) | `7,993 / 7,993 MiB` (`+0`) | **EXACT** |
| **`dec2048_off`** | `off` | Decode tok/s | `21.330 -> 22.732` (**`+6.57%`** / **`+8.42%`** `run3`) | `21.304 -> 21.282` (`-0.10%`) | `8,057 / 8,057 MiB` (`+0`) | **EXACT** |
| **`dec128_mtp`** | `mtp` | Decode tok/s | `37.786 -> 38.113` (`+0.87%` / **`+2.99%`** `run3`) | `37.092 -> 37.489` (`+1.07%`) | `7,997 / 7,997 MiB` (`+0`) | **EXACT** (`83.72%` acc) |
| **`dec2048_mtp`** | `mtp` | Decode tok/s | `26.443 -> 26.717` (`+1.04%` / **`+4.47%`** `run3`) | `25.305 -> 25.979` (`+2.66%`) | `8,061 / 8,061 MiB` (`+0`) | **EXACT** (`79.07%` acc) |
| **`pf512`** | `off` | Prefill tok/s | `403.252 -> 404.970` (`+0.43%`) | `405.288 -> 404.392` (`-0.22%`) | `8,057 / 8,057 MiB` (`+0`) | **EXACT** |
| **`pf2048`** | `off` | Prefill tok/s | `570.920 -> 569.498` (`-0.25%`) | `569.681 -> 569.150` (`-0.09%`) | `8,057 / 8,057 MiB` (`+0`) | **EXACT** |
| **`pf4096`** | `off` | Prefill tok/s | `484.202 -> 483.351` (`-0.18%`) | `484.062 -> 483.050` (`-0.21%`) | `8,057 / 8,057 MiB` (`+0`) | **EXACT** |
| **`parity_3`** | `off` & `mtp` | 3 x 64 tok | `off == mtp == v1.2.43` (3/3) | `off == mtp == v1.2.43` (3/3) | n/a | **EXACT (3/3)** |

### (b) `Q4_PROF=1` CPU Compute/Slot & Pinned H2D Upload Delta

| Case | `v1.2.43` Base CPU/Slot | `Qwen4-Max` R2A KEEP | `Mistral 5 Nano` R2D KEEP (#1) | `Mistral 5 Nano` R2D H2D Upload Delta |
|---|---:|---:|---:|---:|
| **`dec128_off`** | `215.90 us/slot` | `183.7 us/slot` (`-14.9%`) | **`176.85 us/slot` (`-18.1%`)** | **`-49.3%`** (`0.069 -> 0.035 s`) |
| **`dec2048_off`** | `205.66 us/slot` | `191.7 us/slot` (`-6.8%`) | **`165.35 us/slot` (`-19.6%`)** | **`-42.1%`** (`0.038 -> 0.022 s`) |
| **`dec128_mtp`** | `166.79 us/slot` | `159.5 us/slot` (`-4.4%`) | **`156.75 us/slot` (`-6.0%`)** | **`-65.8%`** (`0.076 -> 0.026 s`) |
| **`dec2048_mtp`** | `138.12 us/slot` | `147.9 us/slot` (`+7.1%` slower) | **`121.88 us/slot` (`-11.8%`)** | **`-66.7%`** (`0.042 -> 0.014 s`) |

### (c) Why Both Finalists Stalled on Pascal `sm_61` CUDA Kernels in Rounds 3-4

On `Qwen4-35B-A3B-FITQ` (`4.0 bpw`), the hot `CODE = 4/5/6` specialized kernels already compiled with **`0` spills at `4 CTAs/SM`** on `sm_61`. The remaining spills sat in fallback `CODE == -1` / generic `TC = 4` kernels. Both finalists encountered trade-offs on this workload.
- **Texture-cache `__ldg` pitfalls:** Calling `__ldg` on `__shared__` memory (`s_xq` when `ROT_K == 512`) faults immediately (`R3A`). Routing streaming weights through Pascal's 24 KiB read-only cache coincided with new spills and may have evicted reused activations (`R4A`). Adding `asm volatile("ld.global.cs...")` inserts a scheduling barrier with no `.CS` opcode benefit on `sm_61` (`R3D`).
- **Occupancy trade-off:** Relaxing `CODE == -1` / generic `TC = 4` kernels down to `1 CTA/SM` (`160` regs, `12.5%` warp occupancy) eliminated spills cleanly (`R4D`), but MTP decode gains were inconsistent. Lower occupancy may have limited the GPU's ability to hide memory latency.

---

## 5. Verdict, Limits, and Next Steps

### Verdict
1. **Mistral 5 Nano won this task.** Its Round 2D patch earned the highest code-quality score (`8.5 / 10`) and improved all four median decode results. Its largest gain was `+6.57%` at 2,048 tokens with drafting off. Both accepted patches matched the greedy reference output and added `0 MiB` of measured VRAM.
2. **Advance Round 2D to cross-platform checks.** Against the baseline it reduced CPU time per expert slot by 6.0% to 19.6% and upload time by 42% to 67% without changing GPU kernels. Qwen4-Max achieved larger median MTP gains, but its CPU time per slot rose 7.1% at 2,048 tokens with MTP. Keep the original Pascal launch bounds because Round 4D failed to improve MTP consistently.

### Limits & What Remains Unchecked
- **Single target engine, single workstation:** All 12 submissions targeted one hybrid Pascal/AVX2 optimization problem (`Qwen4-35B-A3B-FITQ 4.0 bpw` on an 8 GB Tesla P4 + i7-8700). Treat this as concrete evidence of real systems-engineering reliability under strict blind verification, not a universal ranking.
- **No-shell blind constraint:** Models worked with file tools only (no compiler or hardware feedback inside the loop), which amplified C++ language-semantics traps (`static thread_local` capture in R2B, `__ldg`-on-`__shared__` in R3A, missing member/capture errors in R1C/R2C) and rewarded disciplined mental tracing.
- **Cross-platform gates pending before shipping:** Runtime tests used Linux `sm_61` + AVX2. Before merging Round 2D, check AMD ROCm/HIP (`gfx1100` / `gfx1151`), Windows MSVC + CUDA, Intel Arc SYCL, NVIDIA Volta `sm_70`, and Apple Metal / non-AVX2 scalar fallbacks.
