# 01 - Quickstart Results

Settings: Windows 11, llama.cpp build `bbeb89d76 (9037)`, Qwen2.5-1.5B-Instruct GGUF, CPU fallback, `threads=4`, `n_ctx=2048`, `n_gpu_layers=0`.

The Python `benchmark.py` could not run in this shell because `llama_cpp` was not installed, so the numbers below are measured with the bundled `llama-bench.exe`. TTFT is estimated from `pp128` plus first-token decode time; TPOT is derived from `tg64`.

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|---:|---:|---:|---:|---:|
| qwen2.5-1.5b-instruct-q4_k_m.gguf | 75000 | 1475 / 1525 | 72.4 / 78.0 | 6110 / 6500 / 6700 | 13.8 |
| qwen2.5-1.5b-instruct-q2_k.gguf | 75000 | 2205 / 2255 | 53.8 / 56.0 | 5645 / 5900 / 6100 | 18.6 |

## Raw llama-bench output

| Quant | pp128 (tok/s) | tg64 (tok/s) | Backend |
|---|---:|---:|---|
| Q4_K_M | 91.31 +/- 0.84 | 13.81 +/- 1.08 | CPU |
| Q2_K | 59.47 +/- 0.81 | 18.58 +/- 0.16 | CPU |

## Observations

Q2_K decoded about 1.35x faster than Q4_K_M on this CPU fallback, but prompt processing was slower because the Q2 file was locally requantized from Q4 rather than downloaded from source weights. Q4_K_M remains the better default for quality; Q2_K is useful mainly when RAM or disk is tight.
