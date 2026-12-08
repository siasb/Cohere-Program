# Cohere lineup: what a model-delivery TPM needs to know

Read on Dec 9, 2026 from [Cohere models](https://docs.cohere.com/docs/models) and [Model Vault](https://docs.cohere.com/v1/docs/model-vault). Re-check before relying on it; the lineup changes monthly.

## 1. Surfaces (where a model can ship)

- Cohere API (Platform)
- Model Vault: Cohere-managed, isolated, dedicated inference. Zero Data Retention on by default.
- Private deployment (customer's own environment)
- Cloud partners: Amazon SageMaker, Amazon Bedrock, Microsoft Azure, Oracle OCI, OpenRouter
- North: Cohere's agent platform. A vault can be its inference backend.

So "parity" means: the same model behaves the same, and is described the same, on every surface it ships to.

## 2. Model Vault: Standard vs Encrypted

| | Standard | Encrypted |
| --- | --- | --- |
| Data protection | In transit and at rest | Adds confidential computing (protected in use, hardware TEE) + remote attestation |
| Regions | US, EU, Canada | US now; EU and Canada "coming soon" |
| Pricing | Per GPU per hour | Per GPU per hour |
| Cohere handles | Maintenance, deployments, updates, scaling | Same |
| Customer handles | Region, models, GPUs, min/max replicas, monitoring | Same |

Supported models differ per tier (separate supported-model pages). That's a registry field.

## 3. Third-party models

Model Vault also serves open models from other developers: DeepSeek, GLM, MiMo, Gemma, Nemotron, GPT-OSS, Phi, Qwen. The models page gives no IDs or status for them, so in my registry they need their own rows and owners.

## 4. Model ID naming

- Family prefix (`command`, `north`, `embed`, `rerank`, `parse`, `cohere-transcribe`, `tiny-aya`, `c4ai-aya`) + version + tier suffix (`pro`, `fast`, `light`, `nano`, `plus`, `mini`).
- Dated IDs end in MM-YYYY, e.g. `command-a-03-2025`.
- Aliases drop the date and point to a dated model (e.g. `command-r` → a dated Command R).
- Partner IDs differ from Cohere IDs, e.g. Bedrock `cohere.command-r-v1:0` for `command-r-08-2024`.
- `-nightly` names are not live.

## 5. Current flagship generative models (snapshot)

| Model ID | Context / max output | Notes |
| --- | --- | --- |
| `command-a-plus-05-2026` | 128k / 64k | Text + images. API, Azure, OpenRouter |
| `command-a-03-2025` | 256k / 8k | API, Oracle, OpenRouter; Bedrock "coming soon" |
| `command-a-reasoning-08-2025` | 256k / 32k | API only |
| `north-mini-code-1.0` | 256k / 64k | 30B total / 3B active MoE. Production via Model Vault |
| `north-small-translate-1.0` | 16k / 16k | 218B total / 25B active MoE |

## Questions this raises (for the interview)

1. Who decides when an alias moves to a new dated model, and how much notice do partners get?
2. When a model is on API but "coming soon" on Bedrock, who owns that date, and where is it published?
3. How is Standard vs Encrypted availability decided for a third-party model?
4. Is there one registry today that the field answers from, or several?
