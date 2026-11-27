# Nuvotech landing page

Static deployment of the Nuvotech landing page. The content and image assets come from the Nuvotech website; the page structure and styling preserve the Zelvia Webflow landing-page template used for this migration.

## Deploy

GitHub Actions publishes the contents of `site/` to GitHub Pages when a commit is pushed to `main`.

## Local preview

Open `site/index.html` from a local HTTP server, such as `python -m http.server 8000 --directory site`.

The site continues to load its Webflow styles and scripts from their original public CDNs. Nuvotech images displayed on this page are included under `site/images/nuvotech/`.