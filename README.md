<div align="center">

# Axonyx Discover

**Free, passive shadow-AI discovery — deploy in minutes.**

Find ungoverned AI usage across AWS, Azure and Google Cloud from logs you
already have. No agents. No inline proxy. Nothing in the data path.

</div>

---

## Quickstart

```bash
git clone https://github.com/axonyxai/discover-deploy.git
cd discover-deploy
cp .env.example .env
docker compose up -d
```

Then open **http://localhost:3002/shadow-ai/** and add a connector.

Full guide: **[DEPLOY.md](DEPLOY.md)**

---

## What it does

- **Discovers** which AI services your hosts and users are reaching — 80+ services
  and endpoints, including AWS Bedrock, Azure OpenAI / AI Foundry, Google Gemini
  & Agentspace, and prohibited / sovereignty-risk models.
- **Scores** your exposure: risk tier, data volume, user spread, and
  data-sovereignty relative to your home jurisdiction.
- **Stays passive & private:** host/IP/user-level metadata only — never prompt
  content — and all processing stays inside your own container.

## How it connects

| Cloud | Connector |
|-------|-----------|
| AWS | VPC Flow Logs · Route 53 Resolver DNS logs |
| Azure | Azure Monitor / Log Analytics (KQL) |
| Google / any | SIEM / log-export import (CSV) |

---

Discover is the free exposure scan from **[Axonyx](https://www.axonyx.ai)** — the
gateway to the Axonyx AI-governance platform, which adds user identity, content
inspection (DLP), real-time enforcement, and audit-ready compliance evidence.
