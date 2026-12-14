# Track 3: Cloud Native

Build a microservice-driven app designed for large traffic, data volume, and team-scale development.

## Outcome

By the end of this track, each team should have:

- A cloud-native architecture brief.
- A local Buildly Core environment or planned managed deployment.
- One or more generated or hand-built services.
- A frontend or API client.
- Documented service boundaries.
- Deployment workflow for Kubernetes or a managed cloud environment.

## When to Pick This Track

Choose this track when the product needs:

- Multiple services
- High traffic
- Large or complex data models
- Authentication and permissions
- Background jobs or async processing
- API gateway behavior
- Scalable cloud deployment

If the team only needs a static website, use Track 2. If the team needs one containerized app, use Track 1.

## Core Tools

- `buildly-core` - Buildly gateway and microservice foundation.
- `buildly-cli` - CLI tooling for generating and managing Buildly-style applications.
- Docker - local runtime and service packaging.
- Kubernetes or Minikube - local or cloud orchestration.
- AI coding tools - service scaffolding, frontend generation, tests, docs.

References:

- [Buildly Core docs](https://buildly-core.readthedocs.io/en/latest/index.html)
- [Buildly Core quickstart](https://buildly-core.readthedocs.io/en/latest/quickstart.html)
- [buildly-cli GitHub](https://github.com/buildlyio/buildly-cli)
- [Buildly RAD Core overview](https://www.buildly.io/rad-core.html)

## Planning Workflow

Start in Buildly Labs or a GitHub issue:

1. Define the target users and core problem.
2. Identify service boundaries.
3. Decide which services own which data.
4. Define APIs between frontend, gateway, and services.
5. Identify scale requirements and failure modes.
6. Generate AI prompts per service, not one giant prompt for the whole system.

## Local Buildly Core Workflow

Use Buildly Core when teams need the gateway/service architecture locally.

```bash
git clone https://github.com/buildlyio/buildly-core.git
cd buildly-core
docker-compose build
docker-compose up
```

Default local access from the Buildly Core quickstart:

```text
http://127.0.0.1:8080
User: admin
Password: admin
```

## buildly-cli Workflow

Use `buildly-cli` for generated services and cloud-native scaffolding.

```bash
git clone https://github.com/buildlyio/buildly-cli.git
cd buildly-cli
chmod +x *.sh
source dev.sh
```

Suggested flow:

1. Start Minikube or a cloud Kubernetes target.
2. Install or configure Helm if required by the chosen workflow.
3. Stand up Buildly Core.
4. Generate a service from the Labs feature prompt.
5. Connect the service to Buildly Core.
6. Generate or build the frontend.
7. Add tests and API docs.
8. Deploy to Kubernetes or the chosen cloud target.

## AI Service Prompt Pattern

Use one prompt per service:

```text
Build a Buildly-compatible microservice for [domain/service name].

Business responsibility:
[what this service owns]

Data owned:
[entities and key fields]

API surface:
[endpoints or events]

Integrations:
[Buildly Core, auth, queue, database, other services]

Scale expectation:
[traffic/data/concurrency]

Constraints:
- Keep service boundaries clear.
- Do not mix frontend concerns into this service.
- Add tests and API documentation.
- Explain deployment variables and secrets.
```

## Deployment Paths

Recommended deploy engines:

- Local: Docker Compose or Minikube.
- Cloud Kubernetes: EKS, GKE, AKS, DigitalOcean Kubernetes, or another managed Kubernetes platform.
- Supporting tools: Helm, container registry, CI/CD, secrets manager, observability stack.

See [Deploy Engines](Deploy-Engines) for the full deployment workflow.

## Review Checklist

- [ ] Service boundaries are documented.
- [ ] Data ownership is documented.
- [ ] Buildly Core role is clear.
- [ ] buildly-cli usage is documented.
- [ ] Local environment can start.
- [ ] Each service has tests or a documented test plan.
- [ ] Deployment target is selected.
- [ ] Secrets and environment variables are documented without exposing real secrets.
- [ ] Scale assumptions and failure modes are documented.
