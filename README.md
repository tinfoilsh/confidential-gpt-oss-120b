> This repository is no longer maintained. We now use the inference monorepo: [tinfoilsh/inference](https://github.com/tinfoilsh/inference).

# Confidential gpt-oss-120b

Tinfoil configuration for serving `gpt-oss-120b` (OpenAI gpt-oss-120b) with vLLM in a secure enclave.

The model, image digest, and serving flags are pinned in `tinfoil-config.yml` and measured at release time so clients can verify exactly what code the enclave is running.
