# Buildly AI Agent Policy

> **Version:** 1.1
> **Last Updated:** 2026-07-17
> **Scope:** All AI-assisted development in this repository

---

## Purpose

This policy defines how AI coding assistants (GitHub Copilot, Claude, Cursor, ChatGPT, etc.) are used within Buildly development workflows. AI accelerates development—but humans own understanding, quality, and accountability.

---

## Core Principles

### AI Handles
- Scaffolding and boilerplate code
- Repetitive refactors and migrations
- Test generation and expansion
- Documentation drafts
- Code formatting and linting fixes
- Standard CRUD operations
- Pattern-based implementations

### Humans Own
- Architecture decisions
- Business logic design
- Security-sensitive code (auth, encryption, access control)
- Third-party integrations
- Creative and novel implementations
- Performance-critical algorithms
- Final review and approval

---

## Buildathon Standards

This repository participates in a three-track Labs-led buildathon and hackathon program:

| Track | Goal | Deploy Engine |
|-------|------|---------------|
| Build an App | Build a self-contained Docker app from ForgeAppTemplate and submit it to Forge Marketplace | Docker, Forge Marketplace, optional container cloud |
| Build a Free Hosted Website | Build a static website with ForgeWeb and publish it through GitHub Pages | ForgeWeb, GitHub Pages, optional custom domain |
| Cloud Native | Build a microservice app for scale with Buildly Core and Buildly CLI | buildly-core, buildly-cli, Kubernetes/cloud-native tools |

Every participant flow should move from product intent to the right deployed artifact:

1. Define the app idea, feature, and acceptance criteria in Buildly Labs.
2. Generate or capture the initial AI build prompt from the Labs feature.
3. Pick the correct track and deploy engine.
4. Implement the smallest useful version.
5. Run the track-specific validation.
6. Document the deployed URL, package, or cloud target.
7. Explain what AI generated and what humans decided.

### Track Constraints

- Track 1: keep `ops/Dockerfile.app`, `ops/docker-compose.yml`, and `BUILDLY.yaml` aligned; use `./scripts/test-e2e-docker.sh` and `./scripts/screenshots-docker.sh`.
- Track 2: keep ForgeWeb admin local; publish generated `website/` content through GitHub Pages.
- Track 3: document service boundaries, data ownership, secrets, deployment target, and rollback plan.
- All tracks: keep scope explainable, record the initial prompt, and document the deploy engine.

---

## Required Artifacts

Every feature, bugfix, or change must include:

| Artifact | Required | Description |
|----------|----------|-------------|
| Work Item ID | ✅ Yes | Labs feature, GitHub issue, or punchlist item |
| Labs Prompt | ✅ Yes | Initial prompt generated from the Labs feature or a note explaining why none was used |
| Implementation Summary | ✅ Yes | Clear description of what was done |
| AI Self-Review | ✅ Yes | AI's own assessment of the code |
| Human Understanding Confirmation | ✅ Yes | Engineer confirms they understand the code |
| Documentation Updates | If applicable | README, API docs, inline comments |
| Tests | ✅ Yes | Unit, integration, or e2e tests as appropriate |
| Screenshots | For UI changes | Updated files in `marketplace/screenshots/` |
| Deployment Notes | For deployable apps | Target platform and required app/container settings |

---

## Prohibited Practices

1. **Blind Merging**: Never merge AI-generated code without understanding it
2. **Untraceable Changes**: Every change must link to a work item
3. **Broad Rewrites**: Avoid large-scale AI refactors without explicit approval
4. **Security Delegation**: Never let AI write auth, billing, or encryption logic without expert review
5. **Copy-Paste Development**: Don't accept AI suggestions without validation

---

## Code Standards

### Readability First
- Small, focused diffs
- Clear variable and function names
- Comments for non-obvious logic
- Consistent formatting

### Minimal Changes
- Only modify what's necessary
- Don't "improve" unrelated code
- Preserve existing patterns unless explicitly changing them

### Traceability Always
- Link to work items in commits and PRs
- Document AI assistance in PRs
- Explain non-obvious decisions

---

## Review Requirements

Before any PR can be merged:

1. **Human Can Explain**: The author must be able to explain every line of code
2. **Traceability Exists**: Work item ID is present and valid
3. **Risks Acknowledged**: Edge cases and potential issues are documented
4. **Tests Pass**: All automated tests are green
5. **Docker Path Verified**: Docker-first validation passes or a blocker is clearly documented
6. **Docs Updated**: Relevant documentation reflects the change

---

## AI Tool Configuration

All AI tools used in this repository should:

1. Follow the universal engineering prompt in `.ai/PROMPTS/`
2. Respect the constraints in `.github/copilot-instructions.md`
3. Generate structured output matching our templates
4. Prioritize minimal, readable changes

---

## Enforcement

This policy is enforced through:

- PR templates requiring disclosure and confirmation
- Code review checklists
- Automated checks where possible
- Team accountability

---

## Philosophy

> **The AI handles the boring parts. The engineer owns understanding and originality.**

AI is a force multiplier, not a replacement for engineering judgment. Use it to move faster on routine work so you can invest more thought in the work that matters.

---

*This policy is part of the Buildly AI Engineering Standard.*
