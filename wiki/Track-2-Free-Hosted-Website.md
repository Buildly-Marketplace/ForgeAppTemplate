# Track 2: Build a Free Hosted Website

Use GitHub Pages and ForgeWeb to create a free static website, edit it locally, and publish changes through GitHub.

## Outcome

By the end of this track, each team should have:

- A GitHub repository for the website.
- A `website/` folder managed by ForgeWeb.
- GitHub Pages enabled.
- A public GitHub Pages URL.
- Optional custom domain configuration.
- A local workflow for editing and pushing changes.

## When to Pick This Track

Choose this track for:

- Customer landing pages
- Portfolio sites
- Documentation sites
- Event sites
- Small business websites
- Static marketing sites

Do not choose this track when the app needs a database, authenticated users, heavy server logic, or large backend services. Use Track 1 or Track 3 instead.

## Source Tool

ForgeWeb is a local static site generator and admin interface for GitHub Pages.

```bash
git clone https://github.com/Buildly-Marketplace/ForgeWeb.git
```

Local ForgeWeb structure:

```text
your-github-pages-repo/
  website/       Public static site content
  ForgeWeb/      Local admin tool, not deployed
```

## Setup Workflow

1. Create a new GitHub repository for the website.
2. Clone it locally.
3. Clone ForgeWeb.
4. Move or copy ForgeWeb into the website repository.
5. Start ForgeWeb locally.
6. Generate the first site.
7. Commit the `website/` folder.
8. Enable GitHub Pages from the repository settings.

Example:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-SITE-REPO.git
cd YOUR-SITE-REPO

git clone https://github.com/Buildly-Marketplace/ForgeWeb.git
cd ForgeWeb
./start.sh
```

Open:

```text
http://localhost:8000/admin/
```

## Publish to GitHub Pages

After ForgeWeb creates or updates the `website/` folder:

```bash
cd ..
git add website/ .gitignore
git commit -m "Update website"
git push
```

Then in GitHub:

1. Open the repository.
2. Go to Settings -> Pages.
3. Under Build and deployment, choose "Deploy from a branch".
4. Select the branch.
5. Select the `/website` folder if available.
6. Save.

Your site will publish to:

```text
https://YOUR-USERNAME.github.io/YOUR-SITE-REPO/
```

## Custom URL Workflow

Use GitHub Pages custom domain support when a team owns a domain.

1. Verify the domain in GitHub account or organization settings.
2. Add the custom domain in repository Settings -> Pages.
3. Configure DNS with the domain provider.
4. Commit the generated `CNAME` file if GitHub adds one.
5. Enforce HTTPS after DNS is ready.

Reference:

- [GitHub Pages custom domains](https://docs.github.com/articles/setting-up-a-custom-domain-with-pages)

## Editing Workflow

For every content change:

```bash
cd YOUR-SITE-REPO/ForgeWeb
./start.sh
```

Edit locally in ForgeWeb, then:

```bash
cd ..
git status
git add website/
git commit -m "Update site content"
git push
```

GitHub Pages redeploys after the push.

## Validation Checklist

- [ ] Site loads locally through ForgeWeb.
- [ ] `website/index.html` exists.
- [ ] GitHub Pages is enabled.
- [ ] Public URL loads.
- [ ] Custom domain works if configured.
- [ ] ForgeWeb admin files are not deployed as public site content.
- [ ] Team can explain how to edit and publish the next change.

## Deploy Engine

Primary deploy engine:

- ForgeWeb local editor
- GitHub repository
- GitHub Pages
- Optional custom domain

This is the lowest-cost track. It should stay static and simple.
