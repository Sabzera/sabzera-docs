# Sabzera Documentation & Operational Runbooks

Welcome to the Sabzera technical documentation suite.

## Contents

- **[ROADMAP.md](ROADMAP.md)**: Phased implementation roadmap and rollout timeline.
- **[System Architecture](../architect/design_draft.md)**: Master architectural design document.

## Architecture Decisions (Locked In)

- **API Gateway**: Kong Gateway backed by Redis Cluster for sub-millisecond hot-path proxying and sliding-window rate limiting.
- **Key Hashing**: HMAC-SHA256 with KMS/Vault-managed Pepper for sub-millisecond, constant-time validation (`crypto/subtle.ConstantTimeCompare`).
- **Inference Runtime**: vLLM on Kubernetes with KEDA for dynamic event-driven autoscaling (0 to N replicas).
- **Freemium Tier Model**: Strict hardware and model tier isolation (quantized models on spot/preemptible nodes with daily credit limits).
