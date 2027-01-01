# NemoChonk on one RTX 5090

Our Basalt 128K profile delivered **277.3 completion tokens/s** on sequential short prompts, up 11.1% from 249.6. At 130,534 input tokens the first visible answer took slightly longer. This is a separate experiment from Muse Glimmer.

## Setup

The candidate lets the engine temporarily use up to 1,280 MiB of prompt workspace for extra expert copies that it can evict when needed. Both builds used the same local NemoChonk weights, INT8 KV cache, 131,072-token limit, speculation setting 4 and four available request slots. We sent one request at a time for the measurements below. All reported requests had zero cached prompt tokens.

| Short requests | Prior build | Candidate |
|---|---:|---:|
| Completion tokens / elapsed second | 249.64 | 277.25 |
| Median seconds to visible text | 1.250 | 1.122 |
| Estimated mean GPU watts | 352.7 | 374.5 |
| Completion tokens per estimated GPU joule | 0.708 | 0.740 |

We restarted the server for each group and warmed it before timing. The order was A B B A B A A B. Each group had eight technical writing prompts (31–33 input tokens, 1,024 completion tokens each). Keys 0–3 used greedy decoding and 4–7 used temperature 0.7. Completion counts include reasoning. Wall time covers the local streaming request including prompt processing. The timing ends at stream completion.

## Long-context retrieval

Each build had four requests at each length. A synthetic index placed an audit code at the beginning and asked for it at the end. All 16 replies returned the correct code. These probes used a different task from technical writing. They test one retrieval pattern and do not demonstrate general long-context reasoning or independent third-party replication.

| Prompt tokens | Median time to visible text, prior / candidate | Estimated GPU joules per request, prior / candidate |
|---|---:|---:|
| 8,234 | 1.389 / 1.378 s | 371 / 373 |
| 130,534 | 7.149 / 7.229 s | 3,875 / 3,897 |

**Limits.** The candidate drew more power on short prompts but completed them faster, improving estimated tokens per GPU joule by 4.6%. There was no clear long-context speed gain. The sample is small. The two builds can generate different text. No general quality equivalence is claimed.

## Audit

[80 request measurements](measurements.csv) from run 472. Group by name prefix and kind. Divide total completion tokens by total wall seconds. For each request multiply mean NVML power in milliwatts by wall seconds and divide by 1,000 to estimate GPU joules. Divide total tokens by summed joules. The sampler waited 50 ms between polls and recorded the sample count. This approximation excludes host energy and server startup. Visible latency measures the first nonblank answer content, excluding hidden reasoning. Weights, generated text and private engine code are excluded.
