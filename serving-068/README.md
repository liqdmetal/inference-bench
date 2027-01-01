# 5,142 output tokens/s across 512 slots on one RTX 5090

LiQDMetal · Muse Glimmer 1.5 30B · Experimental CUDA engine, round 068

**The median per-request rate was 12.72 tokens/s.** At this setting (late26u), p95 request time was 12.57 seconds. The engine processed 229,472 output tokens in 43.334 seconds including prefill. This measures aggregate throughput on a short, repeated workload.

**The math is inexact.** On a separate teacher-forced test, late26u agreed with the quantized reference's top choice 94.06% of the time. Negative log likelihood (NLL) rose from 1.77312 to 1.79748. Across all six configurations, no complete generated response matched its reference token for token.

| Configuration | Total tok/s | Median tok/s per request | Added NLL | Top choice agreement |
|---|---:|---:|---:|---:|
| late19d | 5,384.3 | 13.32 | +0.03090 | 93.05% |
| late22d | 5,338.9 | 13.21 | +0.03162 | 92.91% |
| late24d | 5,312.8 | 13.13 | +0.03080 | 92.74% |
| late26d | 5,295.4 | 13.09 | +0.03006 | 93.25% |
| **late26u** | **5,141.7** | **12.72** | **+0.02436** | **94.06%** |
| late26 | 4,866.5 | 12.02 | +0.01585 | 95.53% |

We selected the lowest observed NLL increase among runs above 5,000 tokens/s. Each configuration ran once. Small differences may be noise.

## What changed

Attention projections use FP8 throughout. MLP projections start in NVFP4. The number in each label counts final layers where we use FP8 for down projections (d), gate and up projections (u), or all three (no suffix). Keeping gate and up in FP8 for the final 26 layers gave better observed agreement than keeping only down in FP8.

## How to read the data

- [Timings](results.csv) cover 2,048 requests cycling through six prompts, with four requests per slot and fixed output budgets. Divide output tokens by synchronized wall seconds. Timing includes prompt processing and generation after model loading and graph capture. It excludes network and external queue time.
- [Quality](quality.csv) uses the same quantized TCQ model with dense FP32 reference projections. The scoring batch was 48. The slots column identifies the associated serving run. NLL covers 8,160 predictions over 32 text windows. The standard error uses window means. Top-choice agreement covers 8,192 positions. These metrics do not measure task accuracy or quality against the original unquantized model.
- These are author measurements. The tables allow arithmetic checks. Prompts, token IDs, model weights and private engine code are excluded. Independent reproduction and long-context performance remain open.

[Single-request experiment and checkpoint details](../)

The [Hugging Face dataset](https://huggingface.co/datasets/liqdmetal/Muse-Glimmer-1.5-30B-TCQ-RTX-5090-Benchmarks/tree/1359b44e3a7147613d31c971b02e544b9b0a21fc) contains 168 timing rows from earlier single-stream experiments (032–034). Use the two CSVs above for round 068. The workloads and concurrency differ, so dividing the headline rates would give a misleading speedup.
