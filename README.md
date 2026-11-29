# Atom Plan Website

Public landing page for Atom Plan.

- Static site: single-file HTML/CSS/JS
- Hosting: GitHub Pages via GitHub Actions
- Product application source: maintained separately in a private repository

## Deployment

The workflow in `.github/workflows/pages.yml` publishes the repository root to GitHub Pages on every push to `main`.

In repository settings, enable GitHub Pages and select **GitHub Actions** as the build and deployment source. After that, pushes to `main` deploy the site.
