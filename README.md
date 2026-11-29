hi, hcl here.

i run vLLM on a DGX Spark (GB10, sm_121) and fix stuff when it breaks there.
if your PR touches SM12x code i'll probably try it on the box.

merged in vllm, GB10 ones first:

- [#69021](https://github.com/vllm-project/vllm/pull/69021) Inkling 2 TMA path on SM12x, 1.2-1.5x
- [#57378](https://github.com/vllm-project/vllm/pull/57378) NVML fallback on GB10
- [#54048](https://github.com/vllm-project/vllm/pull/54048) cuBLAS router GEMM on family-120 / GB10
- [#58232](https://github.com/vllm-project/vllm/pull/58232) Spark GPQA eval config
- [#58149](https://github.com/vllm-project/vllm/pull/58149) ModelState max_model_len
- 6 more small fixes (config, openai api, reasoning parsers)

test scripts and results from the box: [gb10-vllm-notes](https://github.com/hclsys/gb10-vllm-notes)
