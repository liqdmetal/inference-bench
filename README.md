# LiQDMetal inference benchmarks on one GeForce RTX 5090

## NemoChonk

[Single-user speed, GPU energy and long-context retrieval](nemo-472/) · 277.3 completion tokens/s on short prompts. Median time to visible text was 7.23 seconds with 130,534 input tokens.

## Muse Glimmer 1.5 30B

**[512-slot serving experiment](serving-068/)** · 5,142 aggregate output tokens/s, 12.72 median tokens/s per request. Mixed precision changes the answers. See all six runs and their quality measurements.

## Single-stream benchmark

LiQDMetal experimental CUDA engine, round 036. One request at a time.
The six-prompt repeat delivered **346.96 decode tokens/s** and
**309.08 output tokens/s including prefill**. The separate three-prompt
holdout delivered **205.82 decode tokens/s**. Prompt choice matters.

| Suite | Trials | Output tokens | Verification passes | Decode tok/s | Including prefill |
| --- | ---: | ---: | ---: | ---: | ---: |
| Initial mixed run | 18 | 2,016 | 408 | 348.64 | 310.48 |
| Mixed repeat | 18 | 2,016 | 408 | 346.96 | 309.08 |
| Holdout | 9 | 1,152 | 336 | 205.82 | 194.11 |

## Setup

The engine reads the [LayerFit 3.5-bit TCQ checkpoint](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-3.5bit/tree/77b02206973a21f07117b9a457fbe10cd59f7cde)
using native CUDA projections. We used a packed FP8 draft path, CUDA
graphs, paired residual RMSNorm, and the burst speculation policy with
a greedy reference guard at margin 0.20. The verifier processes up to
16 positions in one request. This width does not count concurrent users.

Each workload ran three times. The mixed suite generates 160 tokens each
for debugging, fiction and SQL, 48 each for code and prose, and 96 for
Python. The holdout uses 128 tokens per request. This is a short generation
test with preloaded weights and an already prepared engine.

## Audit the numbers

Filter [timings.csv](timings.csv) by suite. Divide the sum of output tokens
minus one token per trial by the sum of decode seconds. For throughput
including prefill, divide all output tokens by summed synchronized wall
seconds. These timings exclude network and queue delays.

All 45 trials of this configuration matched the greedy token IDs of the
same quantized model. An unguarded control diverged on the story workload.
The guard stayed enabled. Exactness here measures agreement with the
quantized reference. Quality relative to the original weights remains open.

These are author measurements. The public data lets readers recalculate
the rates. It excludes prompts, token IDs, model weights and private engine
source. Independent reproduction, long-context testing
and comparisons under matched power limits remain open.
