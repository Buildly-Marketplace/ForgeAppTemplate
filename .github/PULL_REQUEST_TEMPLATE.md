# Pull Request

## Work Item
<!-- Required: Link to Labs feature, GitHub issue, or punchlist item -->
**ID:** 
**Link:** 
**Labs Prompt Source:**

---

## Type
<!-- Check one -->
- [ ] 🚀 Feature
- [ ] 🐛 Bug Fix
- [ ] 📚 Documentation
- [ ] 🧪 Tests
- [ ] 🔧 Refactor
- [ ] 🏗️ Infrastructure
- [ ] 🧹 Chore

---

## Summary
<!-- Brief description of what this PR does -->


---

## Changes
<!-- List the key changes made -->
- 
- 
- 

---

## Buildathon Readiness

- [ ] Feature intent came from Buildly Labs or a linked GitHub issue
- [ ] Initial AI prompt is attached, linked, or summarized
- [ ] Track is selected below
- [ ] Deploy engine is documented
- [ ] Track-specific validation has run or blocker is documented

### Track

- [ ] Track 1: Build an App
- [ ] Track 2: Build a Free Hosted Website
- [ ] Track 3: Cloud Native

### Track-Specific Checklist

- [ ] Track 1: Docker image builds from `ops/Dockerfile.app`
- [ ] Track 1: App listens on port `8000` in Docker
- [ ] Track 1: Required `data-testid` hooks are preserved or tests were updated
- [ ] Track 1: `BUILDLY.yaml` remains accurate
- [ ] Track 2: ForgeWeb admin remains local and generated `website/` content is what gets published
- [ ] Track 2: GitHub Pages branch/folder and custom domain notes are documented
- [ ] Track 3: Service boundaries, data ownership, secrets, and cloud target are documented

---

## AI Assistance Disclosure

### Was AI used in this PR?
- [ ] Yes, AI assisted with code generation
- [ ] Yes, AI assisted with tests
- [ ] Yes, AI assisted with documentation
- [ ] No AI assistance was used

### If AI was used:
<!-- Describe how AI was used and which parts were AI-generated -->


---

## AI Self-Review
<!-- If AI-assisted, include the AI's self-review here -->

<details>
<summary>AI Self-Review (expand)</summary>

- [ ] Changes are minimal and focused
- [ ] Code follows existing patterns
- [ ] No security concerns introduced
- [ ] Edge cases are handled
- [ ] Error handling is appropriate

**AI Notes:**

</details>

---

## Human Understanding Confirmation

**I, the author of this PR, confirm:**

- [ ] ✅ I understand what this code does
- [ ] ✅ I understand WHY it was implemented this way
- [ ] ✅ I can explain this code to another engineer
- [ ] ✅ I have reviewed all changed files
- [ ] ✅ I take responsibility for this code

---

## Risk Assessment

### Potential Risks
<!-- List any risks or edge cases -->
- 

### Mitigation
<!-- How are risks being addressed? -->
- 

---

## Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] Docker E2E passed: `./scripts/test-e2e-docker.sh`
- [ ] Screenshots generated: `./scripts/screenshots-docker.sh`
- [ ] GitHub Pages publish verified
- [ ] Cloud-native deployment/smoke test verified
- [ ] Manual testing completed
- [ ] No tests needed (explain below)

**Testing Notes:**


---

## Documentation

- [ ] README updated
- [ ] API documentation updated
- [ ] Inline comments added
- [ ] devdocs updated
- [ ] Deployment notes updated if app/cloud settings changed
- [ ] No documentation changes needed

---

## Deployment Target

<!-- Check if this PR prepares the app for a deployed demo. -->
- [ ] Not applicable
- [ ] Forge Marketplace
- [ ] GitHub Pages
- [ ] Google Cloud Run
- [ ] AWS ECS Express Mode
- [ ] DigitalOcean App Platform
- [ ] Kubernetes / cloud-native platform
- [ ] Other:

**Deployment notes:**
- Dockerfile path:
- Container port:
- Required environment variables:
- Cleanup/cost notes:

---

## Checklist

- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] No unnecessary changes included
- [ ] All tests pass
- [ ] No new warnings introduced
- [ ] Work item is linked and valid

---

## Screenshots / Recordings
<!-- If applicable, add screenshots or recordings -->


---

## Related Links
- Labs Feature: 
- GitHub Issue: 
- Punchlist Item: 
- Design Doc: 
- ADR: 

---

*By submitting this PR, I confirm adherence to the [Buildly AI Engineering Standard](../ops/standards/ai-engineering-standard.md).*
