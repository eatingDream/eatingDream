<div align="center">

# eatingDream

**AI Inference Systems (SGLang / MLX / CUDA / llama.cpp) · Apple Silicon Tools · Open-Source Contributor**

[Website](https://eatingdream.dev) · [AI Digest](https://ai.dreamsi.cc) · [Antigravity Plugins](https://github.com/eatingDream-antigravity-plugins) · [X](https://x.com/eating_dream)

</div>

Focused on low-level LLM/VLM inference optimization (MoE offloading, quantization kernels, KV cache & disaggregation, speculative decoding), Apple Silicon native utilities, and developer tooling.

## Live Contribution Index

- **All Merged External PRs**: [github.com/pulls (merged)](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3AeatingDream+-user%3AeatingDream)
- **Open External PRs**: [github.com/pulls (open)](https://github.com/pulls?q=is%3Apr+is%3Aopen+is%3Apublic+author%3AeatingDream+-user%3AeatingDream)
- **External Code Reviews**: [github.com/pulls (reviewed)](https://github.com/pulls?q=is%3Apr+is%3Apublic+reviewed-by%3AeatingDream+-author%3AeatingDream)

## Selected Upstream Contributions

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp)** | AArch64 NEON, Server, Quantization | Merged [`#35666`](https://github.com/ggml-org/llama.cpp/pull/35666) (`imatrix` guard); open: NEON `IQ4_XS × Q8_K` +21–29% ([`#35753`](https://github.com/ggml-org/llama.cpp/pull/35753)), `--models-preset` `conf.d` dir ([`#35751`](https://github.com/ggml-org/llama.cpp/pull/35751)) |
| **[`sgl-project/sglang`](https://github.com/sgl-project/sglang)** | Multimodal, Disaggregation, Triton, MoE | Open: NumPy M-RoPE 23–62× ([`#61114`](https://github.com/sgl-project/sglang/pull/61114)), Mori+Ascend NumPy KV plans 67–197× ([`#61113`](https://github.com/sgl-project/sglang/pull/61113)), SM89 Split-K BF16 GEMM ([`#60603`](https://github.com/sgl-project/sglang/pull/60603)), diffusion batch compaction ([`#60538`](https://github.com/sgl-project/sglang/pull/60538)), paged-experts HC guard ([`#55514`](https://github.com/sgl-project/sglang/pull/55514)) |
| **[`jundot/omlx`](https://github.com/jundot/omlx)** | MLX Decode, KV Cache, MoE Offload, macOS | Open: skip inert `ThinkingBudgetProcessor` readbacks 2.5–5.8× ([`#6985`](https://github.com/jundot/omlx/pull/6985)), Ask AI model aliases ([`#6984`](https://github.com/jundot/omlx/pull/6984)), unpadded BatchKVCache mask ([`#6879`](https://github.com/jundot/omlx/pull/6879)), `F_NOCACHE` MoE offload ([`#6146`](https://github.com/jundot/omlx/pull/6146)) |
| **[`jesdga95/basalt`](https://github.com/jesdga95/basalt)** | Serving, VRAM/RAM Tiering | Merged [`#4211`](https://github.com/jesdga95/basalt/pull/4211) (`gemma4` tool-call parsing); adopted code reviews on [`#4252`](https://github.com/jesdga95/basalt/pull/4252), [`#4230`](https://github.com/jesdga95/basalt/pull/4230), [`#4407`](https://github.com/jesdga95/basalt/pull/4407), [`#4408`](https://github.com/jesdga95/basalt/pull/4408) |
| **Other Merged PRs** | Tooling, ML, Runtimes | [`anomalyco/tear#357`](https://github.com/anomalyco/tear/pull/357) · [`Sudhendra/pretrain-index#2`](https://github.com/Sudhendra/pretrain-index/pull/2) · [`synchopate/llama-modchip#87`](https://github.com/synchopate/llama-modchip/pull/87) · [`HappyFox001/CleanJepa#279`](https://github.com/HappyFox001/CleanJepa/pull/279) · [`scarletkc/colab-playground#177`](https://github.com/scarletkc/colab-playground/pull/177) |

## Selected Projects

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **[`qwen4-lookahead`](https://github.com/eatingDream/qwen4-lookahead)** | Python · MLX · CUDA · C++20 | 41.46 MB FP16 cross-layer 4-stream HyperConnection MoE lookahead router and 0-bit lossless offloading accelerator for `Qwen4-35B-A3B` across oMLX, Strata, SGLang, and PyTorch/CUDA. |
| **[`mac-discharge`](https://github.com/eatingDream/mac-discharge)** | Swift · C · AppleSMC | Native Apple Silicon battery discharge, `[min% ~ max%]` cycling, and charge-limit utility with a privilege-separated root SMC daemon, `CDHash`-verified IPC, and `45 °C` thermal cutoff. |
| **[`ai-digest`](https://github.com/eatingDream/ai-digest)** | Rust · TypeScript | Automated pipeline distilling ~155+ AI sources into a bilingual (EN / 简体中文) daily & weekly briefing at [ai.dreamsi.cc](https://ai.dreamsi.cc). |
| **[`eatingDream-antigravity-plugins`](https://github.com/eatingDream-antigravity-plugins)** | Rust · MCP | Single-binary macOS agent workflow plugins (`context-radar`, `clam-guard`, `remote-cast`, `colab-deck`). |
