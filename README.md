<div align="center">

# eatingDream

**AI Inference Systems (SGLang / MLX / CUDA / llama.cpp) · Apple Silicon Tools · Open-Source Contributor**

[Website](https://eatingdream.dev) · [AI Digest](https://ai.dreamsi.cc) · [Antigravity Plugins](https://github.com/eatingDream-antigravity-plugins) · [X](https://x.com/eating_dream)

</div>

Focused on low-level LLM/VLM inference optimization (MoE offloading, quantization kernels, KV cache & disaggregation, speculative decoding), Apple Silicon native utilities, and developer tooling.

## Live Contribution Index

- **All Merged External PRs**: [github.com/pulls (merged)](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3AeatingDream+-user%3AeatingDream+-user%3AeatingDream-antigravity-plugins)
- **Open External PRs**: [github.com/pulls (open)](https://github.com/pulls?q=is%3Apr+is%3Aopen+is%3Apublic+author%3AeatingDream+-user%3AeatingDream+-user%3AeatingDream-antigravity-plugins)
- **External Code Reviews**: [github.com/pulls (reviewed)](https://github.com/pulls?q=is%3Apr+is%3Apublic+reviewed-by%3AeatingDream+-author%3AeatingDream+-user%3AeatingDream+-user%3AeatingDream-antigravity-plugins)

## Selected Upstream Contributions

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[`sgl-project/sglang`](https://github.com/sgl-project/sglang)** | Multimodal, Disaggregation, Triton, MoE | **Merged**: paged-experts HC guard ([`#55514`](https://github.com/sgl-project/sglang/pull/55514)), CPU CI precopy stub ([`#62913`](https://github.com/sgl-project/sglang/pull/62913)) · **Open**: NumPy M-RoPE 23–62× ([`#61114`](https://github.com/sgl-project/sglang/pull/61114)), Mori+Ascend NumPy KV plans 67–197× ([`#61113`](https://github.com/sgl-project/sglang/pull/61113)), SM89 Split-K BF16 GEMM ([`#60603`](https://github.com/sgl-project/sglang/pull/60603)), diffusion batch compaction ([`#60538`](https://github.com/sgl-project/sglang/pull/60538)), plus 5 attention/VLM/disagg fixes ([`#55723`](https://github.com/sgl-project/sglang/pull/55723), [`#60467`](https://github.com/sgl-project/sglang/pull/60467), [`#60472`](https://github.com/sgl-project/sglang/pull/60472), [`#60479`](https://github.com/sgl-project/sglang/pull/60479), [`#60541`](https://github.com/sgl-project/sglang/pull/60541)) |
| **[`jundot/omlx`](https://github.com/jundot/omlx)** | MLX Decode, KV Cache, MoE Offload, macOS | **Merged**: skip inert `ThinkingBudgetProcessor` readbacks ([`#6985`](https://github.com/jundot/omlx/pull/6985)), effective per-model status API ([`#6988`](https://github.com/jundot/omlx/pull/6988)), Ask AI model aliases ([`#6984`](https://github.com/jundot/omlx/pull/6984)) · **Open**: unpadded `BatchKVCache` causal SDPA ([`#6879`](https://github.com/jundot/omlx/pull/6879)), `F_NOCACHE` MoE offload ([`#6146`](https://github.com/jundot/omlx/pull/6146)) |
| **[`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp)** | AArch64 NEON, Server, Quantization | **Merged**: `imatrix` zero-source op guard ([`#35666`](https://github.com/ggml-org/llama.cpp/pull/35666)) · **Open**: NEON `IQ4_XS × Q8_K` +21–29% ([`#35753`](https://github.com/ggml-org/llama.cpp/pull/35753)), `--models-preset` `*.ini` directory ([`#35751`](https://github.com/ggml-org/llama.cpp/pull/35751)) |
| **[`hydra-db/selfgraph`](https://github.com/hydra-db/selfgraph)** | Code Indexing, Performance | **Merged**: skip unchanged code-index parsing via input/graph fingerprint ([`#2137`](https://github.com/hydra-db/selfgraph/pull/2137)) |
| **[`scarletkc/colab-playground`](https://github.com/scarletkc/colab-playground)** | Colab Runtimes, SSH, Reliability | **Merged**: [`#95`](https://github.com/scarletkc/colab-playground/pull/95), [`#97`](https://github.com/scarletkc/colab-playground/pull/97), [`#99`](https://github.com/scarletkc/colab-playground/pull/99), [`#172`](https://github.com/scarletkc/colab-playground/pull/172), [`#177`](https://github.com/scarletkc/colab-playground/pull/177) (watchdog deadlines, rate attribution, OpenSSH `ProxyCommand` escaping, background execution & notebook resilience) |
| **[`jesdga95/basalt`](https://github.com/jesdga95/basalt)** | Serving, VRAM/RAM Tiering | **Merged**: `gemma4` tool-call parsing ([`#4211`](https://github.com/jesdga95/basalt/pull/4211)); adopted code reviews on [`#4230`](https://github.com/jesdga95/basalt/pull/4230), [`#4252`](https://github.com/jesdga95/basalt/pull/4252), [`#4407`](https://github.com/jesdga95/basalt/pull/4407), [`#4408`](https://github.com/jesdga95/basalt/pull/4408) |
| **[`mflux-community/mflux`](https://github.com/mflux-community/mflux)** | MLX Diffusion, SSD Streaming | **Merged**: shared `SSDStream` & FLUX.2 `--ssd-stream` ([`#1070`](https://github.com/mflux-community/mflux/pull/1070)), FLUX 3 Image Klein `--ssd-stream` ([`#1087`](https://github.com/mflux-community/mflux/pull/1087)) · **Open**: Krea 2 `--ssd-stream` ([`#1091`](https://github.com/mflux-community/mflux/pull/1091)) |
| **Other Merged PRs** | Tooling, ML, Runtimes | [`anomalyco/tear#357`](https://github.com/anomalyco/tear/pull/357) · [`Sudhendra/pretrain-index#2`](https://github.com/Sudhendra/pretrain-index/pull/2) · [`synchopate/llama-modchip#87`](https://github.com/synchopate/llama-modchip/pull/87) · [`HappyFox001/CleanJepa#279`](https://github.com/HappyFox001/CleanJepa/pull/279) |
| **Other Open PRs** | MLX, KV Cache, Agents, Speech | [`Neywa-Labs/mlx-vlm#2918`](https://github.com/Neywa-Labs/mlx-vlm/pull/2918) · [`LMCache/LMCache#7744`](https://github.com/LMCache/LMCache/pull/7744) · [`vllm-project/vllm-omni#12918`](https://github.com/vllm-project/vllm-omni/pull/12918) · [`yetone/alma`](https://github.com/yetone/alma/pulls?q=is%3Apr+is%3Aopen+author%3AeatingDream) (`#799`, `#810`, `#820`) · [`aaif-goose/goose`](https://github.com/aaif-goose/goose/pulls?q=is%3Apr+is%3Aopen+author%3AeatingDream) (`#14486`, `#14612`) · [`pingdotgg/t3code#54750`](https://github.com/pingdotgg/t3code/pull/54750) · [`modelscope/ms-swift#10885`](https://github.com/modelscope/ms-swift/pull/10885) · [`QwenAudio/CosyVoice#1981`](https://github.com/QwenAudio/CosyVoice/pull/1981) · [`SWivid/F5-TTS#1355`](https://github.com/SWivid/F5-TTS/pull/1355) |

## Selected Projects

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **[`qwen4-lookahead`](https://github.com/eatingDream/qwen4-lookahead)** | Python · MLX · CUDA · C++20 | 41.46 MB FP16 cross-layer 4-stream HyperConnection MoE lookahead router and 0-bit lossless offloading accelerator for `Qwen4-35B-A3B` across oMLX, Strata, SGLang, and PyTorch/CUDA. |
| **[`mac-discharge`](https://github.com/eatingDream/mac-discharge)** | Swift · C · AppleSMC | Native Apple Silicon battery discharge, `[min% ~ max%]` cycling, and charge-limit utility with a privilege-separated root SMC daemon, `CDHash`-verified IPC, and `45 °C` thermal cutoff. |
| **[`ai-digest`](https://github.com/eatingDream/ai-digest)** | Rust · TypeScript | Single-binary pipeline turning 200+ open AI sources into a bilingual (EN / 简体中文) daily & weekly static briefing site. |
| **[`eatingDream-antigravity-plugins`](https://github.com/eatingDream-antigravity-plugins)** | Rust · MCP | Single-binary macOS agent workflow plugins (`context-radar`, `clam-guard`, `remote-cast`, `colab-deck`, and shared `panel-kit`). |
