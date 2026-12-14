# Track 1: Build an App

Build a self-contained Docker app from the ForgeAppTemplate repository and prepare it for Forge Marketplace.

## Outcome

By the end of this track, each team should have:

- A working app based on ForgeAppTemplate.
- A clear `BUILDLY.yaml` marketplace manifest.
- Passing Docker-first E2E tests.
- Generated marketplace screenshots.
- A Docker image that runs locally on port `8000`.
- A documented deployment path for demo hosting.

## Source Repository

```bash
git clone https://github.com/Buildly-Marketplace/ForgeAppTemplate.git
cd ForgeAppTemplate
chmod +x ops/startup.sh scripts/*.sh
```

## Planning

1. Create a Buildly Labs feature or GitHub issue.
2. Define the user problem and acceptance criteria.
3. Generate an initial AI build prompt.
4. Paste the prompt into the AI coding assistant with this repository open.

Prompt guardrails:

```text
Build inside ForgeAppTemplate.
Keep the first version simple and self-contained.
Use src/index.html unless backend behavior is required.
Preserve or update Robot Framework tests.
Do not add npm or node_modules.
Keep Docker app port at 8000.
```

## Build Workflow

1. Edit `src/index.html`.
2. Keep important UI states discoverable with `data-testid`.
3. Update `tests/robot/smoke.robot` when the user flow changes.
4. Update `tests/robot/screenshots.robot` when screenshots need new states.
5. Update `BUILDLY.yaml` with the new app name, description, tags, and screenshots.

## Local Run

Python mode is useful for quick local iteration:

```bash
./ops/startup.sh start python
./ops/startup.sh status python
./scripts/test-e2e-python.sh
./scripts/screenshots-python.sh
./ops/startup.sh stop python
```

Docker mode is the final validation path:

```bash
./ops/startup.sh start docker
./ops/startup.sh status docker
./scripts/test-e2e-docker.sh
./scripts/screenshots-docker.sh
./ops/startup.sh stop docker
```

## Build the Docker Image

```bash
docker build -f ops/Dockerfile.app -t my-forge-app:local .
docker run --rm -p 8000:8000 my-forge-app:local
```

Open `http://localhost:8000`.

## Forge Marketplace Readiness

Before submission:

- [ ] `BUILDLY.yaml` describes the app, not the starter template.
- [ ] `./scripts/test-e2e-docker.sh` passes.
- [ ] `./scripts/screenshots-docker.sh` passes.
- [ ] `marketplace/screenshots/01-home.png` exists.
- [ ] `marketplace/screenshots/02-primary-action.png` exists.
- [ ] No npm app dependencies were added.
- [ ] Docker image runs locally on port `8000`.
- [ ] README or wiki page explains setup and demo.

## Deploy Engine

Primary deploy engine:

- Docker container
- Forge Marketplace manifest
- Robot Framework validation

Optional demo hosting:

- Google Cloud Run
- AWS ECS Express Mode
- DigitalOcean App Platform
- Any host that can run an HTTP container on port `8000`

See [Deploy Engines](Deploy-Engines) for cloud deployment workflows.
