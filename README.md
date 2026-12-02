# akpandeya.com

Personal website and blog built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com).

**Live site:** https://akpandeya.com

## Tech Stack

- **Framework:** Astro (static site generation)
- **Styling:** Tailwind CSS
- **Content:** Markdown files with frontmatter
- **Deployment:** Oracle Cloud VM via GitHub Actions
- **CI/CD:** GitHub Actions

## Local Development

### Prerequisites

- Node.js 18+ and npm

### Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Visit `http://localhost:4321` to view the site.

### Available Commands

| Command | Action |
|---------|--------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview production build locally |
| `npm run astro` | Run Astro CLI commands |

## Project Structure

```
/
├── public/              # Static assets (favicon, images, robots.txt)
├── src/
│   ├── components/      # Reusable Astro components
│   ├── content/
│   │   └── blog/        # Markdown blog posts
│   ├── layouts/         # Page layouts
│   ├── pages/           # File-based routing
│   │   ├── index.astro  # Landing page / resume
│   │   └── blog/        # Blog pages
│   └── styles/          # Global CSS
├── .github/
│   └── workflows/       # GitHub Actions deployment
└── astro.config.mjs     # Astro configuration
```

## Adding a Blog Post

1. Create a new `.md` file in `src/content/blog/`
2. Add frontmatter with required fields:

```markdown
---
title: "Your Post Title"
description: "Brief description for previews and SEO"
pubDate: 2024-12-20
tags: ["tag1", "tag2"]
draft: false
---

Your content here...
```

3. Commit and push to main branch — the site will automatically deploy via GitHub Actions

## Deployment

The site deploys from GitHub Actions on every push to the `main` branch. After lint, tests and the build pass, the workflow rsyncs `dist/` into `/var/www/akpandeya.com` on the Oracle Cloud VM as user `site-akpandeya`.

The workflow uses two repository secrets:

- `DEPLOY_SSH_KEY` — deploy key restricted on the server to `rrsync -wo /var/www/akpandeya.com` for `site-akpandeya`
- `ORACLE_HOST` — SSH host for the VM; its Ed25519 host key is pinned in `.github/workflows/deploy.yml`

### Manual Deployment

A manual deploy means dispatching the workflow (there is no direct rsync from a local machine):

```bash
gh workflow run deploy.yml
```

## Performance

Target metrics (Lighthouse):
- Performance: >95
- Accessibility: >95
- Best Practices: >95
- SEO: 100

## License

© 2024 Avanindra Kumar Pandeya. All rights reserved.
