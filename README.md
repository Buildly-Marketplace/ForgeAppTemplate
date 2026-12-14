# ForgeAppTemplate

A Buildly Forge starter repository for buildathons and hackathons.

This repo is the working template for **Track 1: Build an App**. The larger program now has three tracks, each with its own deploy engine and workflow:

1. **Build an App** - build a self-contained Docker app from this marketplace template and submit it to Forge Marketplace.
2. **Build a Free Hosted Website** - use GitHub Pages and ForgeWeb to create a free static website with a custom URL, edit it locally, and publish changes through GitHub Pages.
3. **Cloud Native** - use `buildly-core`, `buildly-cli`, AI-assisted service generation, and cloud-native deployment tooling to build scalable microservice apps.

## Documentation Home

Long-form workshop docs should live in the repository's built-in GitHub Wiki.

This repo keeps wiki source pages in `wiki/` so changes can be reviewed in pull requests before being published to the GitHub Wiki. The GitHub Wiki itself is a separate repository at:

```text
https://github.com/Buildly-Marketplace/ForgeAppTemplate.wiki.git
```

If the wiki has not been initialized yet, create the first page from the GitHub UI: repository -> Wiki -> Create the first page. After that, the sync workflow can publish the pages in `wiki/`.

Start with:

- [wiki/Home.md](wiki/Home.md)
- [wiki/Track-1-Build-an-App.md](wiki/Track-1-Build-an-App.md)
- [wiki/Track-2-Free-Hosted-Website.md](wiki/Track-2-Free-Hosted-Website.md)
- [wiki/Track-3-Cloud-Native.md](wiki/Track-3-Cloud-Native.md)
- [wiki/Deploy-Engines.md](wiki/Deploy-Engines.md)

GitHub references:

- [About GitHub Wikis](https://docs.github.com/communities/documenting-your-project-with-wikis/about-wikis)
- [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
- [GitHub Pages quickstart](https://docs.github.com/pages/quickstart)
- [Configuring a custom domain for GitHub Pages](https://docs.github.com/articles/setting-up-a-custom-domain-with-pages)

## Track 1 Quick Start: Build an App

Use this repository when the goal is a containerized app that can be submitted to Forge Marketplace.

### Docker Mode

```bash
chmod +x ops/startup.sh scripts/*.sh

./ops/startup.sh start docker
./ops/startup.sh status docker
./scripts/test-e2e-docker.sh
./scripts/screenshots-docker.sh
./ops/startup.sh stop docker
```

### Python Mode

```bash
chmod +x ops/startup.sh scripts/*.sh

./ops/startup.sh start python
./ops/startup.sh status python
./scripts/test-e2e-python.sh
./scripts/screenshots-python.sh
./ops/startup.sh stop python
```

### Build the App Image

```bash
docker build -f ops/Dockerfile.app -t forge-app-template:local .
docker run --rm -p 8000:8000 forge-app-template:local
```

Open `http://localhost:8000`.

## Repository Map

```text
BUILDLY.yaml                         Marketplace manifest
src/                                 App source for Track 1
ops/                                 Docker, Compose, and startup scripts
scripts/                             Test and screenshot runners
tests/robot/                         Robot Framework E2E tests
marketplace/screenshots/             Generated marketplace screenshots
wiki/                                Source pages for GitHub Wiki
.ai/                                 AI policy and reusable prompts
.github/                             CI, issue templates, PR template, wiki sync
devdocs/                             Repo-local standards and templates
```

## Track 1 Acceptance Contract

Submissions based on this template should satisfy:

1. `BUILDLY.yaml` accurately describes the app.
2. `./scripts/test-e2e-docker.sh` exits `0`.
3. `./scripts/screenshots-docker.sh` generates required screenshots.
4. `marketplace/screenshots/01-home.png` exists.
5. `marketplace/screenshots/02-primary-action.png` exists.
6. No `package.json`, `package-lock.json`, or `node_modules` are added.
7. The app container listens on port `8000`.

## License

MIT - See [LICENSE](LICENSE) for details.
