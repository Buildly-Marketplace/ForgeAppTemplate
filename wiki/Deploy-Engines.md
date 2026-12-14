# Deploy Engines

Each buildathon track has its own deploy engine. Pick the deployment model that matches the product shape.

## Track 1 Deploy Engine: Docker App + Forge Marketplace

Use for self-contained apps built from ForgeAppTemplate.

### Local Container

```bash
docker build -f ops/Dockerfile.app -t my-forge-app:local .
docker run --rm -p 8000:8000 my-forge-app:local
```

### Required Validation

```bash
./scripts/test-e2e-docker.sh
./scripts/screenshots-docker.sh
```

### Marketplace Package

Required files:

- `BUILDLY.yaml`
- `ops/Dockerfile.app`
- `ops/docker-compose.yml`
- `scripts/test-e2e-docker.sh`
- `scripts/screenshots-docker.sh`
- `tests/robot/`
- `marketplace/screenshots/`

### Optional Cloud Demo Targets

Use a container host when teams need a live URL:

- Google Cloud Run
- AWS ECS Express Mode
- DigitalOcean App Platform
- Any platform that can run a public HTTP container on port `8000`

Minimum settings:

| Setting | Value |
|---------|-------|
| Dockerfile | `ops/Dockerfile.app` |
| Build context | Repository root |
| Container port | `8000` |
| Health check | `/` |

## Track 2 Deploy Engine: ForgeWeb + GitHub Pages

Use for static sites and free hosted web pages.

### Local Edit

```bash
cd ForgeWeb
./start.sh
```

Open:

```text
http://localhost:8000/admin/
```

### Publish

```bash
cd ..
git add website/
git commit -m "Update website"
git push
```

GitHub Pages publishes from the configured branch/folder.

### Custom Domain

1. Verify domain in GitHub.
2. Add domain in repository Settings -> Pages.
3. Configure DNS records.
4. Enforce HTTPS.

References:

- [GitHub Pages quickstart](https://docs.github.com/pages/quickstart)
- [GitHub Pages custom domains](https://docs.github.com/articles/setting-up-a-custom-domain-with-pages)

## Track 3 Deploy Engine: Cloud Native

Use for microservices, high-scale apps, large data systems, and production-style architecture.

### Local Foundation

```bash
git clone https://github.com/buildlyio/buildly-core.git
cd buildly-core
docker-compose build
docker-compose up
```

### CLI Foundation

```bash
git clone https://github.com/buildlyio/buildly-cli.git
cd buildly-cli
chmod +x *.sh
source dev.sh
```

### Cloud Deployment Pattern

1. Choose Kubernetes target: local Minikube, GKE, EKS, AKS, DigitalOcean Kubernetes, or another managed cluster.
2. Create or select a container registry.
3. Build and push service images.
4. Deploy Buildly Core.
5. Deploy generated services.
6. Configure routing through the gateway.
7. Deploy the frontend.
8. Add secrets through the platform secret manager.
9. Add logging, metrics, and health checks.
10. Run smoke tests and load-oriented checks.

### Required Documentation

- Architecture diagram or service map
- Service ownership table
- Environment variables and secrets list
- Deployment commands
- Rollback plan
- Cost and cleanup notes
- Scale assumptions

## Choosing the Right Deploy Engine

| Need | Track |
|------|-------|
| A reusable app component for Forge Marketplace | Track 1 |
| A free static website with simple local editing | Track 2 |
| A large app with APIs, data, auth, and scale | Track 3 |
| A live demo URL for a simple container | Track 1 with cloud container host |
| A custom-domain marketing site | Track 2 |
| A production-like distributed system | Track 3 |
