I run **LLMs locally**, on my own graphics cards, and I measure everything.

## In short

A speed figure without the command, the version and the exact file is not worth much. So I publish all three, with the raw data, for anyone to repeat the measurement or prove it wrong.

Everything runs on [llama.cpp](https://github.com/ggml-org/llama.cpp), on an Intel card for now. Other cards will follow.

## Highlights

- 🚀 Ran a **95-billion-parameter model with a 32 GB card**, at 56 tokens per second: [Mistral 5 Nano in IQ3 on an Arc Pro B70](https://togorot42.github.io/bench-llm-local/site/#server), the rest of the model in RAM.

- 🥊 Put [SYCL against Vulkan](https://togorot42.github.io/bench-llm-local/site/#server) on the B70: SYCL processes long prompts 1.6 to 2.5 times faster, and generates 1.6 to 2.4 times faster on three models out of four.

- 🎯 Checked on 1,150 questions that [going from Q4 to IQ3](https://togorot42.github.io/bench-llm-local/site/#quality) costs nothing measurable in code, reasoning and tool calls. The quality tests follow the method of [llm-quant-bench](https://github.com/yrougy/llm-quant-bench) by Yves Rougy.

- 🐌 Found that an optimization can slow things down: with SYCL, the expert cache of llama.cpp costs Mistral 5 Nano 13 to 30% of its speed.

## In charts

<p align="center">
<a href="https://togorot42.github.io/bench-llm-local/site/#server"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/1a803000277673e02b702dae2293aa0883f9b3ca/charts/b70-moe-generation.svg" alt="Tokens generated per second on the Arc Pro B70, with SYCL and Vulkan: Qwen4 and Mistral 5 Nano, four models"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#server"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/1a803000277673e02b702dae2293aa0883f9b3ca/charts/b70-moe-prompt.svg" alt="Prompt tokens per second on the Arc Pro B70, with SYCL and Vulkan: Qwen4 and Mistral 5 Nano, four models"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#quality"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/1a803000277673e02b702dae2293aa0883f9b3ca/charts/quality.svg" alt="Questions passed by Mistral 5 Nano in Q4 and IQ3: code, reasoning, tool calls"></a>
</p>

## Projects

- 📊 [**bench-llm-local**](https://github.com/togorot42/bench-llm-local) - Speed and quality of local LLMs: raw data, charts, scripts and commands. [See the page](https://togorot42.github.io/bench-llm-local/site/).

- 📏 [**The protocol**](https://github.com/togorot42/bench-llm-local/tree/main/protocol) - The same test for every card: ten measurements, their spread, the power drawn, the checksum of the models, and the test of the public llama.cpp tables ([CUDA](https://github.com/ggml-org/llama.cpp/discussions/15013), [Vulkan](https://github.com/ggml-org/llama.cpp/discussions/10879), [ROCm](https://github.com/ggml-org/llama.cpp/discussions/15021)). First results to come.

My scripts, data and charts are under the MIT + NO CLAUDE License (MITNC-1.0).

## Hardware vendors

🤝 Want a graphics card or an accelerator measured? [Submit it here](https://github.com/togorot42/bench-llm-local/issues/new?template=submit-a-card.yml). Same protocol for everyone, results published as measured, loans and donations disclosed.

## Contact

Found a mistake, or measured something different? [Open an issue](https://github.com/togorot42/bench-llm-local/issues).
