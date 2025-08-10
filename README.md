Custom Hugo Blog (PaperMod)

This repo contains a custom Hugo site using the PaperMod theme with light styling tweaks and a small homepage hero.

Quick start
- Run locally: `hugo server -D`
- Open: http://localhost:1313

Configuration
- Main config: `hugo.yaml`
- Update `baseURL` for production (e.g. your domain or GitHub Pages URL).
- Navigation, social links, and homepage copy live under `params` and `menu` in `hugo.yaml`.

Content
- Posts live in `content/posts/`.
- Create a new post: `hugo new posts/my-post.md` (uses `archetypes/post.md`).
- Sections and taxonomies: `content/posts/`, `content/tags/`, `content/categories/`.
- Search page: `content/search/_index.md` (enabled via JSON output).

Customization
- CSS overrides: `assets/css/extended/custom.css`.
- Extra head tags (fonts/meta): `layouts/partials/extend_head.html`.
- Custom home hero partial: `layouts/partials/home_info.html` (reads `params.homeInfoParams`).

Build
- Production build: `hugo` (outputs to `public/`).

