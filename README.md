hi, hcl here.

i run vLLM on a DGX Spark (GB10, sm_121) and fix stuff when it breaks there.
if your PR touches SM12x code i'll probably try it on the box.

merged in vllm, GB10 ones first:

- [#70823](https://github.com/vllm-project/vllm/pull/70823) Humming for NVFP4 W4A16 on GB10 (prefill -38 %)
- [#69021](https://github.com/vllm-project/vllm/pull/69021) Inkling 2 TMA path on SM12x, 1.2-1.5x
- [#65783](https://github.com/vllm-project/vllm/pull/65783) no cuDNN FP8 ViT attention on SM 12x
- [#57378](https://github.com/vllm-project/vllm/pull/57378) NVML fallback on GB10
- [#54048](https://github.com/vllm-project/vllm/pull/54048) cuBLAS router GEMM on family-120 / GB10
- [#58232](https://github.com/vllm-project/vllm/pull/58232) Spark GPQA eval config
- [#58149](https://github.com/vllm-project/vllm/pull/58149) ModelState max_model_len
- 6 more small fixes (config, openai api, reasoning parsers)

open right now: [#71093](https://github.com/vllm-project/vllm/pull/71093) Humming for gpt-oss MXFP4 MoE on SM12x (prefill -12 %, approved), [flashinfer#11089](https://github.com/flashinfer-ai/flashinfer/pull/11089) GDN CP threshold on GB10 (approved), [#70622](https://github.com/vllm-project/vllm/pull/70622) VLLM_DISABLED_KERNELS fix for NVFP4 W4A16

test scripts and results from the box: [gb10-vllm-notes](https://github.com/hclsys/gb10-vllm-notes)
