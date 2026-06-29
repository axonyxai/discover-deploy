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

You'll be asked to **sign in** with one of the accounts from your master list. Put it
behind your own reverse proxy / TLS if exposing it beyond localhost (and set
`COOKIE_SECURE=1` once you do).

---

## Login accounts & trial

> **Login and the 60-day trial are always enforced.** There is no setting to turn
> either off — every deployment requires a login and disables itself when the trial
> ends.

- **Login is required.** The image is preloaded with a fixed set of accounts; the
  operator holds the plaintext **master list** (only hashes ship, and the app never
  displays passwords). To use your **own** master list instead, set
  `DISCOVER_USERS="user:password,user2:password2"` in `.env` (scrypt-hashed on first
  boot, plaintext never stored or shown).
- **Sessions** are signed cookies. Set `SESSION_SECRET` to a long random string so
  they survive restarts and work across multiple replicas; otherwise one is
  generated and saved in the DB on first boot.
- **Each instance is time-boxed to 60 days.** When the trial ends it shows a "trial
  ended" screen — your data stays in the volume, it's just locked. `TRIAL_DAYS` can
  only make the window **shorter** (1..60); `0`, blank, or values above 60 are
  treated as the 60-day maximum, so the trial can never be disabled or extended.
  `TRIAL_SCOPE=instance` starts the clock at first boot (all logins expire together);
  `TRIAL_SCOPE=user` gives each login its own window from its first sign-in.
- **Extending the trial requires a license from Axonyx.** A licensed/paid instance
  sets `DISCOVER_LICENSE=<signed key>` to extend or remove the time-box (login is
  still required). The key is cryptographically signed — the **only** way to extend
  the trial; a missing, invalid, or tampered key is ignored and the 60-day trial
  applies. Contact Axonyx for a key.

> The trial clock and accounts live in the SQLite DB on the mounted `./data`
> volume, so they persist across restarts and image updates.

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
