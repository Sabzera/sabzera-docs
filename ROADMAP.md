# Sabzera Phased Rollout Roadmap & Milestones

This document details the step-by-step phased rollout strategy for Sabzera, prioritizing a **Local-First & GitHub-driven Release 1** before cloud deployment.

---

### Phase 0: Local & GitHub Foundation (Current Release)
- [x] Configure private GitHub organization `sabzera-ai` policies and repository structure (`frontend`, `backend`, `iac`).
- [x] Implement GitHub Actions CI pipeline with automated TruffleHog secret scanning and Semgrep SAST.
- [x] Configure automated container builds and Sigstore/Cosign signing targeting GitHub Container Registry (`ghcr.io`).
- [x] Build local container orchestration in `iac/docker-compose.yml` (PostgreSQL 16, MongoDB 7, Redis 7, Kong Gateway, and Mock Inference engine).
- [x] Enforce pre-commit hooks with `gitleaks` to block unhashed credentials locally.
- [x] Preserve Google Cloud OpenTofu/Terraform infrastructure modules in `iac/gcp/` for future cloud cutover.

---

### Phase 1: Core Control Plane & Authentication (Local Testing)
- [ ] Implement backend key management service (high-entropy keys, HMAC-SHA256 hashing with local Pepper).
- [ ] Connect backend to local PostgreSQL (`organizations`, `api_keys`, `token_usage_ledger`).
- [ ] Connect backend to local MongoDB (`model_configurations` collection).
- [ ] Integrate Firebase Auth SDK in backend (stateless JWT decoding and org ID extraction).
- [ ] Validate end-to-end key validation and Redis cache invalidation on local Kong Gateway.

---

### Phase 2: Dynamic Auto-scaling & Streaming Optimization
- [ ] Optimize Kong Gateway for unbuffered Server-Sent Events (SSE) token streaming.
- [ ] Build usage metering background worker that flushes token consumption logs to PostgreSQL.
- [ ] Add optional local vLLM CPU/GPU container runner alongside the mock engine.
- [ ] Benchmark local Kong rate limiting with k6 (sliding-window RPM/TPM tests).

---

### Phase 3: Developer Portal & Dashboard
- [ ] Scaffold Next.js 15 Developer Portal in `frontend/`.
- [ ] Implement Firebase Auth UI (Email/Password & Social OAuth).
- [ ] Build API Key creation, naming, scoping, and instantaneous revocation UI.
- [ ] Build interactive model chat playground in the browser.
- [ ] Connect dashboard to real-time usage metrics and quota visualization.

---

### Phase 4: Google Cloud Production Rollout
- [ ] Run OpenTofu modules in `iac/gcp/` to provision GKE cluster, VPC, and Cloud KMS Pepper.
- [ ] Provision Spot NVIDIA L4 GPU pool with KEDA autoscaler (scale-to-zero).
- [ ] Cut over DNS to Cloudflare edge WAF and configure DDoS mitigation rules.
- [ ] Launch private alpha for paying Pro users, followed by public freemium release.
