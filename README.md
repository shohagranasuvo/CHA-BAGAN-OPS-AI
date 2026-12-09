# CHA-BAGAN OPS AI · GLITCH AGENT

CHA-BAGAN OPS AI is a FinTech incident operations console and backend self-healing platform built for the **AI Builders Hackathon 2026**. It models service-mesh operations for Kolapata Pay Ltd. and follows an eight-stage workflow: **Collect → Observe → Correlate → Attribute → Decide → Remediate → Verify → Learn**. The scenario catalog covers requirements R1–R17 and scenarios A–R.

**[Open the live operator console](https://cha-bagan-ops-ai-rho.vercel.app)** · [Run locally](#run-locally) · [Architecture](#architecture) · [Verification](#verification)

## Two-minute judge tour

Follow Scenario A, a simulated payment-service incident. Start with the screenshots below to see the full story without signing in.

| Step | What to look for |
| --- | --- |
| 1. Spot the incident | [Overview screenshot](docs/images/live-dashboard.jpg) · Read the incident status and error-budget burn. |
| 2. Trace the cause | [Attribution screenshot](docs/images/console/attribution.jpg) · Connect the changed service setting to the evidence and blast radius. |
| 3. Review the proposed response | [Remediation screenshot](docs/images/console/remediation.jpg) · Check the safety gates, approval requirements, and recovery ladder. |
| 4. Find the evidence | [Audit screenshot](docs/images/console/audit.jpg) · See where the console records evidence categories and agent timing. |

## Screenshots

### Overview

[![Live CHA-BAGAN dashboard showing Scenario A incident status, SLO burn rate, and root-cause attribution](docs/images/live-dashboard.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/)

The signed-in Overview shows Scenario A, with the GLITCH AGENT summary, incident status, error budget, and root-cause attribution.

### Incident operations

| Incidents | SLO and burn rate |
| --- | --- |
| [![Incident totals, lifecycle status, affected services, and daily severity](docs/images/console/incidents.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/incidents) | [![Service error budgets, multi-window burn alerts, and excluded errors](docs/images/console/slo.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/slo) |

| Attribution | Remediation |
| --- | --- |
| [![Root-cause evidence, changed service settings, and blast radius](docs/images/console/attribution.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/attribution) | [![Remediation safety checks, required approval, recovery ladder, and risk map](docs/images/console/remediation.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/remediation) |

### Agent, audit, and tests

| GLITCH AGENT Studio | Agent inputs |
| --- | --- |
| [![GLITCH AGENT outcomes, tool latency, and five guardrail layers](docs/images/console/glitch-agent.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/self-heal) | [![GLITCH AGENT input controls for JSON, Git diffs, webhooks, and Fault Lab](docs/images/console/glitch-agent-input.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/self-heal) |

| Audit trail | Test runner |
| --- | --- |
| [![Audit event counts, agent timing, and evidence categories](docs/images/console/audit.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/audit) | [![Unit and contract testing, load and concurrency testing, and GLITCH AGENT checks](docs/images/console/tests.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/tests) |

### Account and recovery

| Sign in | Create an account |
| --- | --- |
| [![CHA-BAGAN sign-in screen on Vercel](docs/images/live-sign-in.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/login) | [![CHA-BAGAN registration screen on Vercel](docs/images/live-sign-up.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/signup) |

| Profile controls | Change password |
| --- | --- |
| [![Profile header with the change-password link and personal fields cropped out](docs/images/console/profile.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/profile) | [![Empty password change form with password requirements](docs/images/console/change-password.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/change-password) |

| Request a reset link | Expired reset link |
| --- | --- |
| [![Password recovery form for requesting a reset email](docs/images/console/forgot-password.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/forgot-password) | [![Expired reset link screen with an option to request a new link](docs/images/console/reset-link-expired.jpg)](https://cha-bagan-ops-ai-rho.vercel.app/reset-password) |

## Operator Console

| View | What you can do |
| --- | --- |
| Overview (`/`) | Review service and incident status, telemetry mode, and platform health. |
| Incidents (`/incidents`) | Inspect incident evidence, track lifecycle transitions, and review verification results. |
| SLO (`/slo`) | Inspect multi-window burn rates, review exclusions, and manage objectives. The API supports OpenSLO export. |
| Attribution (`/attribution`) | Correlate telemetry with change events, inspect blast radius, and review evidence gaps. |
| Remediation (`/remediation`) | Review remediation plans, approval requirements, and safety decisions. Operators can use the emergency kill switch when needed. |
| GLITCH AGENT (`/self-heal`) | Inspect self-healing cases, verification results, commit approvals, and rollback history. Server-sent events update the view. |
| Audit (`/audit`) | Inspect the record of incident and agent decisions. |
| Tests (`/tests`) | View test progress and results when the demo runner is enabled and the required local tools are available. |
| Profile (`/profile`) | Manage the operator profile and avatar. The account flow also supports password changes and resets. |

## Live Deployment

| Component | Hosting | Health check |
| --- | --- | --- |
| Next.js operator console | [Vercel](https://cha-bagan-ops-ai-rho.vercel.app) | [Frontend API proxy](https://cha-bagan-ops-ai-rho.vercel.app/api/ops/healthz) |
| NestJS API | Railway | [Backend liveness](https://backend-production-c49edbf5.up.railway.app/healthz) |

The [production deployment workflow](.github/workflows/deploy.yml) runs on pushes to `main` that include changes outside documentation and supports manual dispatch. It deploys the `backend/` directory to Railway and builds and deploys the `frontend/` directory on Vercel. It checks Railway readiness and Vercel's API proxy after deploying.

- **Railway** uses the [backend Dockerfile](backend/Dockerfile). Configure the database and authentication settings in the runtime environment. Run the outbox worker as a separate service with `npm run worker` and the same `DATABASE_URL` as the API. The readiness check requires a reachable database and a recent worker heartbeat.
- **Vercel** uses `BACKEND_URL` as the API origin for `/api/ops/*` and the GLITCH AGENT event stream. Set it to the Railway backend origin in the Vercel project environment.
- **GitHub Actions** needs `RAILWAY_TOKEN` and `VERCEL_TOKEN` as repository secrets. The workflow also accepts Railway project and service variables and Vercel project and organization secrets. The [Actions page](https://github.com/shohagranasuvo/CHA-BAGAN-OPS-AI/actions) shows the status of each deploy.

## Run Locally

Use **Node.js 24** and npm. The Compose setup requires Docker with Compose v2. The direct setup requires a reachable PostgreSQL database.

### Docker Compose

From the repository root, start PostgreSQL, the migration-and-seed job, both API replicas, the worker, Nginx, and the observability stack.

```bash
docker compose -f backend/docker-compose.yml up -d --build
curl --retry 30 --retry-all-errors --retry-delay 2 -fsS http://127.0.0.1:8080/readyz
```

In a second terminal opened at the repository root, start the frontend and open [localhost:3001](http://localhost:3001).

```bash
cd frontend
npm ci
BACKEND_URL=http://127.0.0.1:8080 npm run dev
```

After installing the frontend dependencies, `./run.sh ha` starts the Compose stack and frontend together. Use `./run.sh stop` to stop the Compose services.

### Direct PostgreSQL Setup

Start from `backend/`. Copy [`.env.example`](backend/.env.example) to `.env`, set `DATABASE_URL`, and configure database TLS for your instance. For loopback development with PostgreSQL TLS disabled, use `DATABASE_SSL=disable`.

```bash
cd backend
cp .env.example .env
# Edit .env before continuing.
npm ci
npm run build
npm run phase1 -- migrate
npm run seed
npm run start:prod
```

Run `npm run worker` from `backend/` in a second terminal. In a third terminal, run `npm ci` and `npm run dev` from `frontend/`. Next.js defaults to `http://127.0.0.1:3000` for the API. `GET /healthz` checks process liveness, while `GET /readyz` checks the database and worker heartbeat.

### Local Demo Accounts

The local seed uses the default password `ChaBaganDemo!2026` unless you set `DEMO_USER_PASSWORD` for the seed process.

| Role | Local demo email | Scope |
| --- | --- | --- |
| SRE | `sre@chabagan.ops` | Incident operations, SLOs, remediation, and operational controls |
| Platform engineer | `platform@chabagan.ops` | Platform operations and source patch or rollback approvals |
| Service owner | `ledger.owner@chabagan.ops` or `payments.owner@chabagan.ops` | Attribution and remediation decisions scoped to the assigned team |
| Engineering manager | `manager@chabagan.ops` | Read-only oversight |

Generate the local scenario data with `npm run sample:scenarios` and `npm run sample:generate` from `backend/`. See the [demo guide](TEST_CASES.md) for the incident workflows and the [backend README](backend/README.md) for fixture import and replay.

## Architecture

```mermaid
flowchart LR
  Console["Next.js operator console"] --> Proxy["Nginx in local Compose"]
  Proxy --> API["NestJS API replicas"]
  API --> Domain["Incident, SLO, attribution, and remediation domain"]
  API --> Database[("PostgreSQL")]
  Worker["Outbox and remediation worker"] --> Database
  Domain --> Reasoning["Reasoning port with Gemini and rules adapters"]
  API --> Telemetry["OpenTelemetry, Prometheus, Loki, and Tempo"]
  API --> Gmail["Optional Gmail OAuth alerts"]
  Worker --> Gmail
```

The diagram shows the local Compose topology. The backend follows a ports-and-adapters architecture, with domain logic in `backend/src/domain/` and external integrations in adapters. The build runs an [architecture test](backend/test/architecture/hexagonal-boundary.spec.ts) that enforces the domain import boundary.

- **Incident operations** combine a lifecycle state machine, an approval and safety chain, idempotent commands, and a GitOps saga with compensation.
- **GLITCH AGENT** checks proposed patches in an isolated sandbox, records a SHA-256 snapshot before applying a source patch, and supports rollback after failed verification.
- **Agent governance** uses input checks, an allowlisted tool interface, output validation, code-enforced policy, and execution budgets. Gemini reasoning can fall back to deterministic rules when the provider is unavailable.
- **Alerting** can send critical incident and approval notifications through Gmail OAuth. See the [frontend environment example](frontend/.env.example) and [backend environment example](backend/.env.example) for supported settings.

### Repository Map

| Path | Contents |
| --- | --- |
| [`frontend/`](frontend/) | Next.js pages, console components, backend proxy, and event-stream route |
| [`backend/src/domain/`](backend/src/domain/) | Domain model, use cases, ports, policies, and the bounded agent loop |
| [`backend/src/adapters/`](backend/src/adapters/) | HTTP, CLI, worker, PostgreSQL, telemetry, reasoning, and Git adapters |
| [`backend/typeorm/`](backend/typeorm/) | TypeORM migrations and demo seed |
| [`backend/config/`](backend/config/) and [`backend/infra/`](backend/infra/) | Adapter configuration, policy, Nginx, and observability wiring |
| [`backend/test/`](backend/test/) and [`backend/fixtures/`](backend/fixtures/) | Automated verification and scenario data |

Switch between fixture or live telemetry, fixture or Git change events, rules or LLM reasoning, and simulated or local Git remediation via [adapter configuration](backend/config/adapters.config.yaml). The shipped service-mesh and Kubernetes scenarios use a simulated control plane. Production users should interpret the demo results in the context of the adapters and data sources configured for that environment.

## API Reference

These are backend-relative paths. The frontend proxies ordinary API requests under `/api/ops/` and exposes a dedicated self-healing stream at `/api/self-heal/stream`. Console actions are subject to server-side role checks.

| Area | Selected endpoints |
| --- | --- |
| Health and metrics | `GET /healthz`, `GET /readyz`, `GET /meta/status`, `GET /metrics` |
| Services and SLOs | `GET /services`, `GET /slo`, `PATCH /slo/:service`, `GET /slo/export` |
| Incidents and agent | `GET /incidents`, `GET /incidents/:id`, `GET /agent/status` |
| Self-healing | `GET /self-heal/status`, `GET /self-heal/cases`, `GET /self-heal/cases/:id`, `GET /self-heal/stream` |
| Account and alerts | `GET /auth/me`, `PATCH /auth/me`, `GET /notifications/email/status` |

## Verification

Run the backend and frontend commands from a fresh checkout after installing their dependencies.

```bash
cd backend
npm ci
npm run build
npm run lint
npm test
npm run test:e2e

cd ../frontend
npm ci
npm run lint
npm run build
```

The [Phase 1 CI workflow](.github/workflows/phase1.yml) also runs PostgreSQL integration tests, restart and replay checks, and API/worker failover and telemetry outage checks against the Compose stack.

| Evidence | Where to look |
| --- | --- |
| Requirements R1–R17 and scenarios A–R | [Delivery map](backend/docs/phase-map.md) and [master verification guide](TEST_CASES.md) |
| Self-healing, approval, verification, and rollback | [GLITCH AGENT verification guide](GLITCH_AGENT_TEST_CASES.md), [unit tests](backend/test/unit/self-heal/self-heal.spec.ts), and [end-to-end tests](backend/test/e2e/self-heal.e2e-spec.ts) |
| Platform meta-observability, idempotency, and failover | [Judge demo](backend/docs/judge-demo.md), [Phase 1 CI](.github/workflows/phase1.yml), and [implementation handoff](HANDOFF.md) |
| Design decisions and system boundaries | [C4 diagrams](backend/docs/c4-architecture.md) and [architecture decision records](backend/docs/adr/) |

## License

[MIT](LICENSE)
