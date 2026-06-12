Use this with Fable 5. Produce a phased infrastructure plan, then use Opus or Sonnet to
execute each phase sequentially. Structure the plan as:
  Phase 1 — Local Docker validation (all services start, ports reachable)
  Phase 2 — OpenTofu VPS provisioning (provider-agnostic, AWS as default)
  Phase 3 — Ansible VPS configuration (OS, Docker, kernel params, mounts)
  Phase 4 — OpenHands + AI tooling layer
  Phase 5 — Cloudflare Zero Trust + Caddy routing + monitoring

Each phase must produce a working, testable artifact before the next begins.

---

EXECUTION MODE — DRY RUN (CRITICAL)

No real credentials are available. Every command that would talk to an external service
must be validated without actually calling that service. Follow these rules strictly:

OpenTofu:
- Run `tofu init` and `tofu validate` to verify module structure and syntax
- Run `tofu plan` with a mock tfvars file (fake IPs, dummy tokens, placeholder ARNs)
- NEVER run `tofu apply` or `tofu destroy`
- Mock tfvars must be committed as terraform.tfvars.example with a comment: "replace before apply"

Ansible:
- Run all playbooks with `--check --diff` (dry-run mode) against a mock inventory
- Mock inventory uses 127.0.0.1 as the target host with ansible_connection=local
- Any task that cannot be dry-run (e.g. requires a real SSH target) must be clearly marked
  with a comment: "# REQUIRES REAL HOST — skipped in dry-run"

Docker Compose:
- Run `docker compose config` to validate all override and compose files
- Run `make up` locally to confirm all services start with mock environment variables
- Services that require real external credentials (AWS keys, Datadog API key) must have
  a no-op fallback or be guarded by an optional Docker Compose profile

NOTIFICATION_WEBHOOK testing:
- Use https://webhook.site as a throwaway mock endpoint
- Generate a fresh webhook.site URL and use it as NOTIFICATION_WEBHOOK during testing
- Confirm the POST payload is received and log the webhook.site response in the output
- Document the exact payload shape so the user can wire it to Slack/Telegram later

Cloudflare config:
- Validate cloudflared config.yml syntax using `cloudflared tunnel ingress validate`
  (this does not require a real tunnel token)
- Caddyfile: validate with `caddy validate --config Caddyfile`
- Do NOT attempt to create or connect any real tunnel

Makefile / scripts:
- Run `make init`, `make plan`, `make provision` in dry-run mode as described above
- All targets must succeed without real credentials before this is considered done

The goal is: every config file is syntactically valid, every command runs to completion,
and a real deployment only requires substituting credentials and running `make apply`.

---

GOAL

Set up a fully automated, reproducible development VPS for AI-assisted development using
OpenHands. Everything must be scriptable. Running the automation against any fresh VPS or
locally should produce an identical, working environment.

---

ARCHITECTURE DECISIONS

Networking/access: Cloudflare Zero Trust (cloudflared tunnel). No inbound ports open on VPS.
All developer access via wacoelho.com subdomains through Cloudflare Access.

IaC tooling:
- OpenTofu (infrastructure provisioning) — runs inside Docker, no local install required
- Ansible (VPS configuration) — runs inside Docker, no local install required
- Provide a Makefile (and optionally package.json scripts) with shortcuts for all common
  operations: init, plan, apply, provision, destroy, ssh, logs
- All OpenTofu and Ansible commands run inside Docker — no local install required

VPS-agnostic design (CRITICAL REQUIREMENT):
- OpenTofu must use a provider abstraction: providers/aws/, providers/hetzner/,
  providers/digitalocean/, providers/hostinger/ — each implements the same interface
- Generic outputs: server_ip, data_volume_id, provider_name
- Ansible inventory is built from OpenTofu outputs — it never references AWS-specific concepts
- AWS t4g.xlarge (ARM64, 16GB RAM, us-east-1) is the STARTING deployment target only
- The goal is to migrate providers without rewriting Ansible or application config
- Document the migration checklist (new provider module → tofu apply → same ansible-playbook)

Persistent storage:
- Block storage volume, 100GB, mounted at /data — persists independently of instance lifecycle
- Provider-specific implementation: EBS (AWS), Block Storage (DigitalOcean/Hetzner), Volume (Hostinger)

Local-first: everything must work locally with `make up` before VPS deployment.

---

APPLICATION STACK (already exists at ~/development/ts/)

Repo layout must be preserved on VPS (cross-repo build dependency):
  ~/development/ts/backend/   — NestJS API (port 3000)
  ~/development/ts/iam/       — Keycloak IAM (port 8081), builds from this dir
  ~/development/ts/web/       — Frontend Vite/React (port 5173)
  ~/development/ts/sdk/       — Library only, no Docker

Services (currently spread across backend/ and iam/ compose files):

DATABASES — merge into a single PostgreSQL 17.6 instance with multiple databases:
  - Database: talent-stream (app)
  - Database: keycloak (IAM/Keycloak)
  - Database: semaphore (SemaphoreUI)
  Implement via docker-compose.override.vps.yml — do NOT modify existing compose files.
  The override removes the iam-postgres service, removes the iam-postgres-data external
  volume dependency, and updates KC_DB_URL to point to the unified postgres instance.
  This also eliminates the startup-order dependency on the external volume.

OTHER SERVICES:
  - Redis 6.0 (port 6379)
  - Elasticsearch 8.17.0 (port 9200)
    REQUIRED: vm.max_map_count=262144 must be set in Ansible (sysctl, persisted via
    /etc/sysctl.d/). Elasticsearch will silently fail without this.
  - Kafka 4.2.0 KRaft mode (port 9092)
  - Keycloak (port 8081)
    KC_HOSTNAME must be injected from environment — never hardcoded to "localhost".
    On VPS: must match the public Cloudflare subdomain (e.g. iam.wacoelho.com).
    On local: localhost or host.docker.internal.
  - Datadog agent (optional, profile: monitoring — requires DD_API_KEY, skipped in dry-run)

Startup order: iam → backend → web
(Once postgres is unified, Keycloak just needs postgres healthy — no external volume dependency)

ARM64 validation required:
- Verify provectuslabs/kafka-ui has a linux/arm64 build
- Verify iam/docker/images/keycloak/Dockerfile builds on arm64
- Flag any images that are x86-only and propose alternatives

---

DOCKER-IN-DOCKER

OpenHands runs in Docker and needs to run the app's Docker services.
- Use Docker socket mount (/var/run/docker.sock) — do NOT use --privileged mode
- Document the security tradeoff: socket mount gives OpenHands full Docker access on host
- The /data volume must be bind-mounted into the OpenHands container so project files persist

---

OPENHANDS + AI TOOLING

- OpenHands latest version, running in Docker
- Exposed via Cloudflare tunnel at openhands.wacoelho.com
- Google Chrome must be available (headless-capable) for OpenHands to validate its own work
- Claude Code CLI installed on host (persistent auth via /data volume)
- OAuth authentication on a headless VPS:
  The VPS has no browser session. Provide a documented, working flow for authenticating
  Claude Code, Keycloak admin setup, and any other OAuth-gated tool.
  Preferred approach: device flow where supported, or a temporary SSH-over-tunnel session
  for one-time browser-based auth that stores credentials in /data.

Provisioning UI — SemaphoreUI:
- Runs in Docker, uses the shared PostgreSQL instance (database: semaphore)
- Provides web interface for triggering Ansible playbooks and viewing run logs
- Exposed at semaphore.wacoelho.com (developer-only, Cloudflare Access)
- Replaces the need to SSH in for re-provisioning or re-running playbooks
- State/history persists to /data volume

---

REMOTE ACCESS (Cloudflare Zero Trust + Caddy)

All routes via wacoelho.com. Caddy handles internal routing; cloudflared handles ingress.

Developer-only (restricted to wac.almeida@gmail.com AND wallace@talentstream.co via
Cloudflare Access):
  - openhands.wacoelho.com   → OpenHands UI
  - semaphore.wacoelho.com   → SemaphoreUI (Ansible/OpenTofu run interface)
  - db.wacoelho.com          → pgAdmin (profile: debug:db)
  - iam.wacoelho.com         → Keycloak admin (port 8081)
  - search.wacoelho.com      → Elasticvue (profile: debug:search)
  - kafka.wacoelho.com       → Kafka UI (profile: debug:kafka)

Team-accessible (no Cloudflare Access restriction):
  - app.wacoelho.com         → frontend (port 5173)

Database remote access (DBeaver):
  Expose PostgreSQL via SSH-over-Cloudflare-tunnel (preferred) or a dedicated Cloudflare
  Access TCP tunnel. Document the DBeaver connection string and required cloudflared config.

SSH access: available only via `cloudflared ssh` — no open port 22.

---

ASYNC / FIRE-AND-FORGET SCENARIO

I need to send a prompt to OpenHands and step away (go to sleep). Requirements:
- OpenHands sessions must not timeout during long-running AI tasks
- Session logs persist to /data/openhands/logs/
- Notification when a session completes or errors: POST to a configurable NOTIFICATION_WEBHOOK
  env var. Implement at least one ready-to-use example (Slack incoming webhook or Telegram bot).
- During dry-run: test the notification POST using a webhook.site throwaway URL.
  Confirm delivery and log the received payload in the build output.

---

MONITORING (cost-conscious)

External uptime monitoring:
  - Uptime Robot free tier (50 monitors, 5-min checks) — monitor openhands.wacoelho.com only.
  - Provide setup instructions (no self-hosted infra needed).
  - Dry-run: document the setup steps; no account required to validate the config files.

Cost monitoring:
  - AWS Budgets alert: configure a monthly budget threshold of $80/month with email alert to
    wac.almeida@gmail.com. Implement via OpenTofu.
  - Dry-run: validate the OpenTofu resource definition with `tofu plan` using mock credentials.
    Do not apply.
  - When migrating providers, document the equivalent cost alert setup for each provider.

Do NOT add Uptime Kuma or other self-hosted monitoring — RAM budget is already tight.
Do NOT add paid monitoring services.

---

SECRETS

- No hardcoded credentials anywhere in committed files
- .env.example files document all required vars with placeholder values
- All services must start locally using only the values in .env.example (no real secrets needed)
- Dev defaults in existing compose files (Redis password 123123, Keycloak admin/admin) must
  be overridden via the VPS override compose — document which vars to rotate
- OpenTofu state may contain sensitive outputs — document state backend security
  (at minimum: S3 backend with encryption for AWS; document equivalent for other providers)

---

PROVIDERS

OpenTofu module structure:
  modules/server/         — provider-agnostic interface (variables, outputs)
  providers/aws/          — EC2 t4g.xlarge, EBS, security group (egress-only), Elastic IP
  providers/hetzner/      — stub with documented variable mapping and block storage equivalent
  providers/digitalocean/ — stub with documented variable mapping and block storage equivalent
  providers/hostinger/    — NOTE: Hostinger has no official OpenTofu provider as of mid-2025.
                            Check for a community provider first. If none exists, implement as
                            a documented manual step (create VPS via Hostinger dashboard, then
                            run ansible-playbook against the IP) with a null_resource wrapper
                            so it integrates with the same Makefile targets.

---

DELIVERABLES

1. docker-compose.override.vps.yml — VPS-specific overrides (unified postgres with all three
   databases, KC_HOSTNAME, SemaphoreUI service, volume mounts for /data). Does not modify
   existing compose files.

2. OpenTofu modules:
   - modules/server/ — provider-agnostic interface
   - providers/aws/ — full implementation
   - providers/hetzner/, providers/digitalocean/, providers/hostinger/ — stubs
   - terraform.tfvars.example — mock values for dry-run validation

3. Ansible playbook — OS hardening, Docker install, kernel params (vm.max_map_count=262144),
   /data mount, cloudflared, startup services. Consumes server_ip from OpenTofu output.
   Validated with --check --diff against a local mock inventory.

4. Caddyfile — routing for all services. Validated with `caddy validate`.

5. cloudflared config.yml — tunnel routes + Cloudflare Access policies (both emails).
   Validated with `cloudflared tunnel ingress validate`.

6. Makefile (and package.json scripts) — shortcuts:
   make init       — tofu init (runs in Docker)
   make plan       — tofu plan with mock tfvars (runs in Docker, safe without credentials)
   make apply      — tofu apply (runs in Docker, requires real credentials)
   make provision  — ansible-playbook --check --diff in dry-run, full run with DEPLOY=1
   make destroy    — tofu destroy (runs in Docker, requires real credentials)
   make up         — local docker compose up with .env.example values
   make ssh        — cloudflared ssh session
   make logs       — logs [service]
   make dry-run    — runs init + plan + provision --check + config validation end-to-end

7. .env.example files for each service layer (all values are placeholders; stack must start
   locally using only these files)

8. docs/ folder (README.md is a hub with links):

   docs/
   ├── providers/
   │   ├── aws.md              — full setup, state backend, cost alerts
   │   ├── hetzner.md          — variable mapping, block storage, migration steps
   │   ├── digitalocean.md     — variable mapping, block storage, migration steps
   │   └── hostinger.md        — manual VPS creation steps + ansible-playbook flow
   └── guides/
       ├── oauth-headless.md        — authenticating Claude Code + Keycloak on headless VPS
       ├── dbeaver-connection.md    — connection string, cloudflared SSH tunnel setup
       ├── notifications.md         — configuring NOTIFICATION_WEBHOOK (Slack + Telegram examples)
       ├── semaphore.md             — connecting SemaphoreUI, adding playbooks, viewing logs
       ├── openhands-connecting.md  — starting a session, OAuth apps, long-running tasks
       ├── monitoring.md            — Uptime Robot setup, AWS Budgets alert, checking service health
       ├── add-remove-providers.md  — migration checklist (AWS → Hetzner/DO/Hostinger)
       └── fire-and-forget.md       — async workflow, notification verification, log locations

   README.md — project hub containing:
   - What this is and what it sets up
   - Quick-start: make dry-run (validate everything) → add real credentials → make apply → make provision
   - Links to all docs above
   - Current provider status table (full / stub / manual)
   - Port and subdomain reference card
   - Secrets rotation checklist

---

NICE TO HAVE (only implement if <1 hour additional work)
- Telegram or Slack integration for responding to OpenHands prompts from mobile
