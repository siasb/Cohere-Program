# cohere-tpm-portfolio

Hands-on portfolio for **model delivery program management**: taking a foundation model from candidate to general availability across API, dedicated (Model Vault-style), private/air-gapped and cloud-partner surfaces, on a monthly cadence.

Built by Imran Shah (Senior TPM, 15+ years: Shopify, 1Password, Zalando, Huawei) over 8 weeks, Dec 2026 to Feb 2027, using Cohere's public API, docs and open-weight models. Everything here uses public information only.

## What's in here

| Folder | What it shows | Status |
| --- | --- | --- |
| [00-launch-kit](00-launch-kit/) | Readiness checklist, go/no-go criteria, rollback triggers, release process, retro template | Planned |
| [01-registry](01-registry/) | Live model registry: name, ID, alias, route, sizing, availability by surface, lifecycle | Planned |
| [02-eval](02-eval/) | Model-selection eval: quality vs cost vs latency, selection memo, decision log entry | Planned |
| [03-serving](03-serving/) | vLLM serving lab: measured memory, TTFT, throughput; serving fact sheet; Helm values | Planned |
| [04-airgap](04-airgap/) | Signed, digest-pinned offline release bundle and runbook | Planned |
| [05-gate](05-gate/) | Delivery-readiness gate as code (GitHub Action on a release PR) | Planned |
| [06-deprecation](06-deprecation/) | Deprecation calendar across partners + customer/partner notice package | Planned |
| [07-regulatory](07-regulatory/) | EU AI Act compliance calendar and partner-model intake questions | Planned |
| [08-decisions](08-decisions/) | Decision log (name, alias, default, sizing) and stakeholder map | Planned |
| [notes](notes/) | Learning notes | Ongoing |

## Ground rules

- No API keys in this repo. Keys live in a local `.env` (see `.env.example`), which is git-ignored.
- Numbers I measured are labelled with date, hardware and settings.
- Where I describe how a real company works, I link the public source.
