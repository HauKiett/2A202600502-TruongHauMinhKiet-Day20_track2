# 02 - llama-server Results

Server command used for measured baseline:

```powershell
D:\AIThucChien\track2_chuyensau_Data\Day20-Track2\llama.cpp\llama-server.exe `
  -m D:\AIThucChien\track2_chuyensau_Data\Day20-Track2\models\qwen2.5-1.5b-instruct-q4_k_m.gguf `
  -ngl 0 --port 8080 --host 127.0.0.1 --ctx-size 2048 --metrics -t 4 -np 4 --no-warmup
```

OpenAI-compatible endpoint worked:

```text
POST /v1/chat/completions
Xin chao! Toi co the giup gi cho ban? Vui long cho toi biet cau ban muon tra.
```

Prometheus metrics after one request:

```text
llamacpp:prompt_tokens_total 40
llamacpp:tokens_predicted_total 24
```

Load test note: Locust was not installed in the local Python environment, so I ran a PowerShell concurrent-request burst against the same endpoint. Replace this with the official 60s Locust screenshots before final LMS submission if time permits.

| Concurrency | Successful requests | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|--:|
| 10 | 10 | 6.1 | 747 | 1648 | 1648 | 0 |
| 50 | 50 | 9.2 | 1879 | 5440 | 5471 | 0 |

Metrics after burst:

```text
llamacpp:prompt_tokens_total 511
llamacpp:tokens_predicted_total 480
llamacpp:requests_processing 0
llamacpp:requests_deferred 0
```

This llama.cpp build did not expose `llamacpp:kv_cache_usage_ratio` in `/metrics`; from the server log the KV cache was 56 MiB for 512 cells per slot across 4 slots.
