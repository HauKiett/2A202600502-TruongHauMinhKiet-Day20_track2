# Bonus - Thread Sweep

Model: `qwen2.5-1.5b-instruct-q4_k_m.gguf`

Backend: CPU fallback from the Windows prebuilt llama.cpp package. CUDA was detected by `nvidia-smi`, but `llama-bench --list-devices` returned no usable GPU device, so `-ngl 99` could not be measured yet.

| Threads | tg64 (tok/s) |
|--:|--:|
| 4 | 22.98 |
| 6 | 20.29 |
| 8 | 20.75 |
| 10 | 19.99 |
| 12 | 18.56 |

## Takeaway

The best CPU decode result came from `-t 4`, not from using all 12 logical threads. This matches the mental model that small quantized local inference is often memory-bandwidth and cache sensitive; adding more threads increases scheduling and cache pressure faster than it adds useful compute.
