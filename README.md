<a href="https://togorot42.github.io/bench-llm-local/site/"><img align="right" width="400" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/charts/best.svg" alt="Tokens generated per second with the best setting of each card, without and with MTP: RTX 4090, Arc Pro B70, Radeon AI PRO R9700 and two RTX 5060 Ti, seven models"></a>

I run **LLMs locally**, on my own graphics cards, and I measure everything.

## In short

A speed figure without the command, the version and the exact file is not worth much. So I publish all three, with the raw data, for anyone to repeat the measurement or prove it wrong.

Everything runs on [llama.cpp](https://github.com/ggml-org/llama.cpp), on NVIDIA, AMD and Intel cards, **all measured in the same machine**: a Ryzen 9 9950X3D with 64 GB of DDR5.

## Highlights

- 🚀 Ran a **95-billion-parameter model with a 24 GB card**, at 89 tokens per second: Mistral 5 Nano in IQ3, an RTX 4090, the rest of the model in RAM and [the expert cache of llama.cpp](https://togorot42.github.io/bench-llm-local/site/#rtx4090-ram).

- 🥊 Compared [four card models in the same machine](https://togorot42.github.io/bench-llm-local/site/#best): the RTX 4090 leads everywhere, and two 16 GB RTX 5060 Ti beat the 32 GB Arc Pro B70 and Radeon AI PRO R9700 on the four models compared.

- ⚡ Took Qwen3.8 27B from 102 to 208 tokens per second on the RTX 4090 with [five patches for llama.cpp](https://github.com/togorot42/llamacpp-rtx4090), without any measurable loss of quality on 750 questions.

- 😴 Found that [processor threads falling asleep](https://togorot42.github.io/bench-llm-local/site/#r9700-spin) hold back the models that are larger than the card: one environment variable takes Mistral 5 Nano from 12 to 55 tokens per second on the R9700.

- 🔌 Saved energy almost for free: with [a limit of 210 W instead of 300](https://togorot42.github.io/bench-llm-local/site/#r9700-power), the R9700 loses 1 to 5% in generation and produces 20 to 41% more tokens per joule.

- 🎯 Checked on 1,150 questions that [going from Q4 to IQ3](https://togorot42.github.io/bench-llm-local/site/#quality) costs nothing measurable in code, reasoning and tool calls. The quality tests follow the method of [llm-quant-bench](https://github.com/yrougy/llm-quant-bench) by Yves Rougy.

<br clear="right">

## In charts

<p align="center">
<a href="https://togorot42.github.io/bench-llm-local/site/#protocol"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/charts/protocol-generation.svg" alt="Tokens generated per second with the default settings: RTX 4090, Arc Pro B70, Radeon AI PRO R9700 and two RTX 5060 Ti, nine models"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#protocol"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/charts/protocol-prompt.svg" alt="Prompt tokens per second, prompt of 4,096 tokens: RTX 4090, Arc Pro B70, Radeon AI PRO R9700 and two RTX 5060 Ti, nine models"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#rtx4090-ram"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/charts/rtx4090-ram.svg" alt="RTX 4090, Qwen4 and Mistral 5 Nano: tokens generated per second by default, with threads kept awake, with the expert cache, with and without MTP"></a>
<a href="https://togorot42.github.io/bench-llm-local/site/#quality"><img width="49%" src="https://raw.githubusercontent.com/togorot42/bench-llm-local/main/charts/quality.svg" alt="Questions passed by Mistral 5 Nano in Q4 and IQ3: code, reasoning, tool calls"></a>
</p>

## Projects

- 📊 [**bench-llm-local**](https://github.com/togorot42/bench-llm-local) - Speed and quality of local LLMs, card by card: raw data, charts, scripts and commands. [See the page](https://togorot42.github.io/bench-llm-local/site/).

- ⚡ [**llamacpp-rtx4090**](https://github.com/togorot42/llamacpp-rtx4090) - llama.cpp made faster for the RTX 4090: five patches, the settings of 14 models, speed and quality measurements.

- 📏 [**The protocol**](https://github.com/togorot42/bench-llm-local/tree/main/protocol) - The same test for every card: three measurements, their spread, the power drawn, the checksum of the models, and the test of the public llama.cpp tables ([CUDA](https://github.com/ggml-org/llama.cpp/discussions/15013), [Vulkan](https://github.com/ggml-org/llama.cpp/discussions/10879), [ROCm](https://github.com/ggml-org/llama.cpp/discussions/15021)).

My scripts, data and charts are under the MIT + NO CLAUDE License (MITNC-1.0).

## Hardware vendors

🤝 Want a graphics card or an accelerator measured? [Submit it here](https://github.com/togorot42/bench-llm-local/issues/new?template=submit-a-card.yml). Same protocol for everyone, results published as measured, loans and donations disclosed.

## Contact

Found a mistake, or measured something different? [Open an issue](https://github.com/togorot42/bench-llm-local/issues).
