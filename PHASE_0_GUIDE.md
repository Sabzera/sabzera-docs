# Phase 0: Local-First & GitHub Setup Guide

This guide details how to set up and run the entire **Sabzera** platform locally and automate your builds using **GitHub Container Registry (GHCR)** and **GitHub Actions** for Release 1—without incurring cloud infrastructure costs.

---

## Architecture Overview (Release 1: Local & GitHub)

```mermaid
flowchart LR
    Dev["Developer (cURL / Frontend UI)"] --> Kong["Kong Gateway (localhost:8000)"]
    Kong -->|"Sliding Window (60 RPM)"| Redis[("Redis (localhost:6379)")]
    Kong -->|"Proxy /v1/chat/completions"| Engine["Local Mock vLLM Engine (localhost:8080)"]
    
    subgraph ControlPlaneLocal ["Local Storage Tier"]
        PG[("PostgreSQL (localhost:5432)")]
        Mongo[("MongoDB (localhost:27017)")]
    end

    subgraph GitHubSupplyChain ["GitHub Security & Delivery Pipeline"]
        GH_Code["GitHub Repos (sabzera-ai)"] --> GH_Actions["GitHub Actions CI"]
        GH_Actions -->|"Secret Scan"| TruffleHog["TruffleHog & Gitleaks"]
        GH_Actions -->|"Build & Push"| GHCR["GitHub Container Registry (ghcr.io)"]
        GH_Actions -->|"Sign Image"| Cosign["Sigstore / Cosign (Keyless)"]
    end
```

---

## Step 1: GitHub Organization & Repository Setup

1. **Create GitHub Organization**:
   - Navigate to [github.com/organizations/plan](https://github.com/organizations/plan).
   - Create your organization: **`sabzera-ai`** (or your personal GitHub account if preferred).
2. **Enable Mandatory Security**:
   - Under **Settings** -> **Organization Security**:
     - Check **Require two-factor authentication (2FA)**.
   - Under **Code security and analysis**:
     - Toggle on **GitHub Secret Scanning**.
     - Toggle on **Secret Scanning Push Protection**.
3. **Create the Three Private Repositories**:
   - `sabzera-frontend`
   - `sabzera-backend`
   - `sabzera-iac`
4. **GitHub Container Registry (GHCR) Permissions**:
   - Under each repository's **Settings** -> **Actions** -> **General** -> **Workflow permissions**:
     - Ensure **Read and write permissions** is selected (allows GitHub Actions to publish to `ghcr.io`).

---

## Step 2: Install Local Development Prerequisites

Ensure the following tools are installed on your machine:
- **Docker Desktop** (or Docker Engine on Linux/WSL2) with Docker Compose v2.
- **Git**.
- **Node.js 20+** (for frontend development).
- **Python 3.11+** (for backend development).

---

## Step 3: Configure Local Environment

1. In your local repository root, copy the environment template:
   ```bash
   cp .env.example .env
   ```
2. The default variables in `.env.example` are pre-configured to work out-of-the-box with the local Docker services.

---

## Step 4: Start the Local Infrastructure Stack

Run the following command from the root of `Sabzera`:

```bash
docker compose -f iac/docker-compose.yml up -d
```

### What Spins Up:
| Service | Local Endpoint | Credentials / Purpose |
| :--- | :--- | :--- |
| **Kong API Gateway** | `http://localhost:8000` | Ingress proxy, rate limiting, and SSE streaming. |
| **Kong Admin API** | `http://localhost:8001` | Declarative configuration inspector. |
| **PostgreSQL 16** | `localhost:5432` | User: `sabzera_admin`, Pass: `sabzera_local_password`, DB: `sabzera`. Auto-migrated with schema and seed data. |
| **MongoDB 7** | `localhost:27017` | DB: `sabzera`. Auto-seeded with Meta Llama 3 and Mistral model profiles. |
| **Redis 7** | `localhost:6379` | In-memory atomic counters for sliding-window rate limiting. |
| **Mock vLLM Engine** | `http://localhost:8080` | High-fidelity OpenAI-compatible streaming mock engine (simulates 25 tokens/s). |

Verify all containers are healthy:
```bash
docker compose -f iac/docker-compose.yml ps
```

---

## Step 5: Test the End-to-End Inference Loop

Send a streaming chat completion request directly through **Kong Gateway** (`localhost:8000`):

```bash
curl -N -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama-3-8b-instruct",
    "messages": [{"role": "user", "content": "Explain serverless AI inference"}],
    "stream": true
  }'
```

You should see real-time Server-Sent Events (SSE) streaming chunks returned through the Kong Gateway:
```
data: {"id": "chatcmpl-local-1700000000", "object": "chat.completion.chunk", "choices": [{"index": 0, "delta": {"content": "Sabzera"}}]}
data: {"id": "chatcmpl-local-1700000000", "object": "chat.completion.chunk", "choices": [{"index": 0, "delta": {"content": " Local"}}]}
data: {"id": "chatcmpl-local-1700000000", "object": "chat.completion.chunk", "choices": [{"index": 0, "delta": {"content": " Engine:"}}]}
...
data: [DONE]
```

### Inspect the Injected Headers:
```bash
curl -I -X POST http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{"messages":[]}'
```
You will observe:
- `X-Sabzera-Gateway: Kong-Local`
- `X-RateLimit-Remaining-Minute: 59`
- `X-RateLimit-Limit-Minute: 60`

---

## Step 6: Install Local Pre-commit Security Hooks

Catch any accidental secret leaks before commits occur:
```bash
pip install pre-commit
pre-commit install
```

---

## Cloud Migration Readiness (Phase 4)
When you are ready to transition from local execution to Google Cloud (GKE + GPU pools), the declarative OpenTofu modules are preserved in [`iac/gcp/`](../iac/gcp/). No architectural rewrites will be necessary.
