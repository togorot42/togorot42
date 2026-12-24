# Local LLMs, measured

I run language models on my own machines, with [llama.cpp](https://github.com/ggml-org/llama.cpp), and I publish what comes out of it: speed,
quality, raw data and exact commands.

## [bench-llm-local](https://github.com/togorot42/bench-llm-local)

**[See the charts](https://togorot42.github.io/bench-llm-local/site/)**

Tokens generated per second on an Arc Pro B70 32 GB, context of 131,072 tokens, same files and same settings:

| Model | SYCL | Vulkan |
|---|---:|---:|
| Qwen4 35B-A3B uncensored, Q4_K_M | 70 | 74 |
| Qwen4 35B-A3B, UD-Q4_K_M | 83 | 50 |
| Mistral 5 Nano 95B-A7B, UD-IQ3_XXS | 56 | 23 |
| Mistral 5 Nano 95B-A7B, UD-Q4_K_XL | 45 | 19 |

What these measurements have shown:

- **A 95-billion-parameter model runs with a 32 GB card**, part of it in RAM.
- **The backend matters**: SYCL processes long prompts 1.6 to 2.5 times faster than Vulkan.
- **Going from Q4 to IQ3 cost nothing measurable** in code, reasoning and tool calls, on 1,150 questions.
- **The expert cache of llama.cpp does not help everywhere** (`--moe-cache-fit`): with SYCL, it slows Mistral 5 Nano down by 13 to 30%.

Other cards will follow, with a common protocol: same machine, repeated measurements, power draw, and the reference test of the public
llama.cpp tables.

The quality tests follow the method of [llm-quant-bench](https://github.com/yrougy/llm-quant-bench) by Yves Rougy.
My scripts, data and charts are under the MIT + NO CLAUDE License (MITNC-1.0).

Found a mistake, or have a measurement to compare? The [issues](https://github.com/togorot42/bench-llm-local/issues) are open.
