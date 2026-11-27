# Hi, I’m Chang Wang 👋

I work on low-bit quantization, efficient inference, and model evaluation. My work spans language models and video diffusion models, from quantization and checkpoint export to runtime integration and evaluation.

## Selected Open-source Contributions

| Project | My contributions |
|---|---|
| **AutoRound** | Added SVDQuant support and Wan2.2 audio-driven video quantization, and enabled SVDQuant NVFP4 checkpoint export for vLLM-Omni. [Release notes](https://github.com/intel/auto-round/releases) · [#2445](https://github.com/intel/auto-round/pull/2445) |
| **vLLM-Omni** | Extended AutoRound NVFP4 support and fixed loading for re-saved Z-Image text encoder weights. [#7721](https://github.com/vllm-project/vllm-omni/pull/7721) · [#9640](https://github.com/vllm-project/vllm-omni/pull/9640) |
| **LLM Compressor** | Fixed AutoRound metadata handling for layers excluded from quantization and added a Llama 3.3 70B MXFP8 example with FP8 attention. [#2695](https://github.com/vllm-project/llm-compressor/pull/2695) · [#3160](https://github.com/vllm-project/llm-compressor/pull/3160) |
| **Compressed Tensors** | Fixed INT4 unpacking for tensors with singleton dimensions. [#987](https://github.com/vllm-project/compressed-tensors/pull/987) |
| **Hugging Face Transformers** | Fixed missing FP8 layer overrides when using tensor parallelism. [#48343](https://github.com/huggingface/transformers/pull/48343) |
| **vLLM on Intel Gaudi** | Added hardware-aligned scaling for FP8 model loading. [Gaudi release notes](https://github.com/HabanaAI/vllm-fork/releases) |

## Model Evaluation

- **Language models** — I benchmark LLMs with [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) and [EvalScope](https://github.com/modelscope/evalscope).
- **Coding agents** — I run [SWE-bench Verified](https://www.swebench.com/verified.html) evaluations with [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent).
- **Video generation** — I compare quantized checkpoints against BF16 baselines with VBench. One public example is the Wan2.2 NVFP4 comparison on 355 matched image–prompt pairs. [VBench](https://github.com/Vchitect/VBench) · [Wan2.2 evaluation](https://huggingface.co/intel-ai/Wan2.2-I2V-A14B-Diffusers-NVFP4-AutoRound#evaluation)

## Quantized Models

Selected AutoRound checkpoints released by [Intel AI on Hugging Face](https://huggingface.co/intel-ai).

- **Wan2.2** — NVFP4 checkpoints for [text-to-video](https://huggingface.co/intel-ai/Wan2.2-T2V-A14B-Diffusers-NVFP4-AutoRound) and [image-to-video](https://huggingface.co/intel-ai/Wan2.2-I2V-A14B-Diffusers-NVFP4-AutoRound).
- **DeepSeek V4 Flash** — [MXFP4](https://huggingface.co/intel-ai/DeepSeek-V4-Flash-MXFP4-Mixed-CT-AutoRound), [NVFP4](https://huggingface.co/intel-ai/DeepSeek-V4-Flash-NVFP4-Mixed-CT-AutoRound), and [NVFP4 E5M3](https://huggingface.co/intel-ai/DeepSeek-V4-Flash-NVFP4-E5M3-Mixed-CT-AutoRound) checkpoints.

## Selected Publications

- **MLSys 2024** · [Efficient Post-training Quantization with FP8 Formats](https://proceedings.mlsys.org/paper_files/paper/2024/hash/dea9b4b6f55ae611c54065d6fc750755-Abstract-Conference.html)
- **NeurIPS 2022 ENLSP Workshop** · [QuaLA-MiniLM](https://neurips2022-enlsp.github.io/papers/paper_11.pdf)
