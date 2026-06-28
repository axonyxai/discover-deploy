# Deploying Axonyx Discover

Axonyx Discover is a free, passive shadow-AI discovery tool. It reads logs you
already have (AWS, Azure, Google Cloud, or any SIEM export), matches outbound
traffic against an AI-service registry, and scores your exposure — with no
agents, no inline proxy, and nothing in the data path.

It runs as a single container and stores everything in an embedded database.

---

## Prerequisites

- A host with **Docker** and **Docker Compose** (2 vCPU / 4 GB RAM is plenty)
- Network egress to whichever log source you connect (or use the SIEM upload path)

---

## 1. Get these files

```bash
git clone https://github.com/axonyxai/discover-deploy.git
cd discover-deploy
```

(Or just copy `docker-compose.yml` and `.env.example` to a folder.)

## 2. Configure

```bash
cp .env.example .env
# edit .env — set jurisdiction and any connector credentials you'll use
```

## 3. Start it

```bash
docker compose up -d
```

The image is pulled from the public registry automatically.

## 4. Open the console

```
http://<this-host>:3002/shadow-ai/
```

Put it behind your own reverse proxy / TLS if exposing it beyond localhost.

---

## 5. Add a connector

In the console, go to **Connectors** and choose:

| Cloud | Connector |
|-------|-----------|
| AWS | **VPC Flow Logs** (IP) or **Route 53 DNS Logs** (domain — most accurate) |
| Azure | **Azure Monitor (KQL)** — covers Firewall, DNS, Sentinel |
| Google / anything | **Import from SIEM** — upload a CSV export |

The wizard walks through the cloud-side setup (log destination, read-only IAM /
service principal, etc.). Credentials are referenced by **environment-variable
name** — set the values in `.env`, never in the connector itself.

---

## Updating

```bash
docker compose pull
docker compose up -d
```

Your scan history persists in the `./data` volume across updates.

---

## Security notes

- Credentials are stored as env-var **names** only — never raw secrets.
- Discover sees host/IP/user-level metadata and destination services — **never
  prompt content**. It performs no TLS interception.
- All processing stays inside your own container; nothing is sent to Axonyx.

Questions? **axonyx.ai**
