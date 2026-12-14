# Anthracite — project homepage

Technical homepage for [Anthracite](https://github.com/anth-panel/anthracite-panel),
published with GitHub Pages at <https://anth-panel.github.io/>.

This page is the entry point to the **project**: what it is, how the engine,
panel, apps and grants fit together, the design principles, and links to the
guides and design documents.

It is intentionally separate from <https://anth-panel.com>, which is the
commercial site and the official app repository/store:

- Product, downloads and commercial adoption: <https://anth-panel.com>
- Official app directory: <https://anth-panel.com/developers>
- Live demo: <https://demo.anth-panel.com>
- Guides and design docs: <https://anth-panel.com/docs>
- Source: <https://github.com/anth-panel/anthracite-panel>

## Stack

Static HTML, CSS and a few lines of JavaScript. No build step, no external
fonts, no trackers.

## Local preview

```sh
python3 -m http.server 4000
# open http://localhost:4000
```

## Deploy

Pushing to `main` runs `.github/workflows/pages.yml`, which assembles the site
and deploys it with GitHub Pages. The product site and its private repository
are not involved.

Apache-2.0. The Anthracite name and icon belong to the project maintainers.
