# tthomas63.dev

Source for [tthomas63.dev](https://tthomas63.dev), my personal engineering portfolio.

The site includes selected software and infrastructure projects, technical notes about recurring engineering problems, and publications and open-source contributions.

## Stack

- [Astro](https://astro.build/) for the static site
- [Bulma](https://bulma.io/) and custom CSS for layout and styling
- GitHub Pages for hosting, deployed through GitHub Actions

## Local development

Requires Node.js 22.23.4 or newer.

```bash
npm ci
npm run dev
```

To verify a production build:

```bash
npm run build
npm run preview
```

## Repository structure

- `src/pages/index.astro` — homepage
- `src/pages/projects/` — project writeups
- `src/pages/notes/` — engineering notes and their index
- `src/layouts/` — shared page layouts
- `src/styles/global.css` — site design and responsive styles
- `public/` — static assets, including favicons
- `.github/workflows/deploy.yaml` — build and deployment workflow

## Deployment

Changes merged into `main` trigger the GitHub Actions workflow, which builds the Astro site and deploys it to GitHub Pages. The canonical site URL is configured in `astro.config.mjs`.
