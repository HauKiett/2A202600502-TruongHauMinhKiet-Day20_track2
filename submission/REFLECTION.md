# Reflection - Lab 20 (Personal Report)

**Ho Ten:** Kim Anh  
**Cohort:** Track 2  
**Ngay submit:** 2026-05-06

---

## 1. Hardware spec

- **OS:** Windows 11 64-bit
- **CPU:** Intel Core i5-13420H
- **Cores:** 8 physical / 12 logical
- **CPU extensions:** AVX2 available
- **RAM:** 24 GB
- **Accelerator:** NVIDIA GeForce RTX 2050, 4 GB VRAM
- **Driver / CUDA:** NVIDIA driver 532.10, CUDA 12.1 from `nvidia-smi`
- **llama.cpp backend da chon:** CUDA target, CPU fallback for measured baseline
- **Recommended model tier:** Qwen2.5-1.5B-Instruct Q4_K_M

**Setup story:** I downloaded the Windows prebuilt llama.cpp CUDA cu12.1 package, extracted the `.exe` and `.dll` files into `D:\AIThucChien\track2_chuyensau_Data\Day20-Track2\llama.cpp`, then downloaded `qwen2.5-1.5b-instruct-q4_k_m.gguf` into the shared `models` folder. CUDA still needs fixing because `llama-bench --list-devices` returned no usable GPU device, so all measured numbers below are CPU fallback.

---

## 2. Track 01 - Quickstart numbers

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| Qwen2.5-1.5B Q4_K_M | 75000 | 1475 / 1525 | 72.4 / 78.0 | 6110 / 6500 / 6700 | 13.8 |
| Qwen2.5-1.5B Q2_K | 75000 | 2205 / 2255 | 53.8 / 56.0 | 5645 / 5900 / 6100 | 18.6 |

**One observation:** Q2_K decoded faster, but Q4_K_M is the better primary model because quality matters more for this lab than saving a few hundred MB. The Q2_K file here was requantized locally from Q4_K_M, so I would download the official Q2_K before final benchmarking if internet is available.

---

## 3. Track 02 - llama-server load test

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 6.1 | 747 | 1648 | 1648 | 0 |
| 50 | 9.2 | 1879 | 5440 | 5471 | 0 |

**KV-cache observation:** This llama.cpp build exposed token and request counters but did not expose `llamacpp:kv_cache_usage_ratio` in `/metrics`. The server log showed CPU KV cache size = 56 MiB with 512 cells per slot and 4 slots. After the burst run, `llamacpp:tokens_predicted_total` reached 480 and there were no deferred requests left.

**Server note:** `/v1/chat/completions` worked with the local Qwen model, and `/metrics` returned non-zero token counters. Locust was not installed locally, so the current table is a PowerShell concurrent burst; for a strict final submission I would rerun the same test with `locust -u 10 -t 1m` and `locust -u 50 -t 1m`.

---

## 4. Track 03 - Milestone integration

- **N16 (Cloud/IaC):** stub: localhost-only serving with `llama-server` on port 8080
- **N17 (Data pipeline):** stub: in-memory batch of three example user queries
- **N18 (Lakehouse):** stub: local in-memory document table instead of Delta/Iceberg
- **N19 (Vector + Feature Store):** stub: `TOY_DOCS` keyword retriever with provenance IDs

**Pipeline timing from `pipeline.py`:**

| Query | Context IDs | Retrieve (ms) | llama-server (ms) | Total (ms) |
|---|---|--:|--:|--:|
| Why is goodput more useful than throughput? | n20-paged, n20-radix, n20-disagg | 0.0 | 10717.9 | 10718.0 |
| What problem does PagedAttention actually solve? | n20-paged, n20-radix, n20-disagg | 0.0 | 3175.2 | 3175.3 |
| When should I think about disaggregated serving? | n20-disagg, n20-paged, n20-radix | 0.0 | 8470.6 | 8470.6 |

**Reflection:** The bottleneck is clearly llama-server generation, not retrieval. That matches expectation because retrieval is a toy keyword lookup in memory, while Qwen is doing all decoding on CPU fallback. Once CUDA offload works, this section should improve the most.

---

## 5. Bonus - The single change that mattered most

**Change:** CPU thread sweep. Best measured decode was `-t 4`, not the default of using more logical threads.

**Before vs after:**

```text
before: -t 12 -> 18.56 tok/s
after:  -t 4  -> 22.98 tok/s
speedup: ~1.24x
```

**Why it works:** For this small quantized model on an i5-13420H, decode is not just "more threads = faster." The model weights and KV cache traffic pressure memory bandwidth and CPU caches. With 12 logical threads, the scheduler has more work to coordinate and the cores compete for cache/memory bandwidth. With 4 threads, each thread does more useful work with less contention, so token generation improves.

The result also explains why fixing CUDA is the next important step. CPU tuning gave a real 24% speedup, but the RTX 2050 should be better suited for the matrix work once llama.cpp can actually see the CUDA device.

---

## 6. Dieu ngac nhien nhat

The surprising part was that the CUDA package included `ggml-cuda.dll` and `nvidia-smi` detected the GPU, but `llama-bench --list-devices` still returned no usable device. The lab therefore became a good reminder to verify the backend, not just the hardware.

---

## 7. Self-graded checklist

- [x] `hardware.json` da commit
- [x] `models/active.json` da commit
- [x] `benchmarks/01-quickstart-results.md` da commit
- [x] `benchmarks/02-server-results.md` hoac CSV tu metrics da commit
- [x] `benchmarks/bonus-*.md` da commit
- [x] It nhat 6 screenshots trong `submission/screenshots/`
- [x] `make verify` / `python scripts/verify.py` exit 0
- [ ] Repo tren GitHub o che do public
- [ ] Da paste public repo URL vao VinUni LMS

---

**Important final note:** The repo is ready structurally. For maximum strictness against the rubric, rerun the official `benchmark.py` after installing `llama-cpp-python`, install Locust, and replace the burst-load screenshots with true 60s Locust screenshots.
