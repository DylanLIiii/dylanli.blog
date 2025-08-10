# Usage Guide: Customize and Publish Your PaperMod Blog

This repo is a Hugo site that uses the PaperMod theme with a few safe overrides. Below is how to customize the site, create posts, and use images.

## Prerequisites
- Hugo Extended installed (check with `hugo version`).
- From this repo root, run locally with: `hugo server -D`.
  - If you hit cache permission issues, add: `--cacheDir "$(pwd)/.hugo_cache"`.

## Run & Build
- Development server: `hugo server -D`
- Production build: `hugo --gc --minify`
  - With explicit cache dir: `hugo --gc --minify --cacheDir "$(pwd)/.hugo_cache"`
- Output goes to the `public/` folder.

## Customize The Site
Most of your site’s configuration lives in `hugo.yaml`.

Common edits:
- `baseURL`: Set to your domain or pages URL before deployment.
- `title`: Shown in the header and page titles.
- `pagination.pagerSize`: Number of posts per list page.
- `taxonomies`: Enable/rename tags, categories, series.
- `outputs.home`: Includes `JSON` for search.
- `markup.highlight`: Chroma syntax theme and options.
- `params`:
  - `homeInfoParams.Title` and `homeInfoParams.Content`: The small hero on the homepage.
  - `defaultTheme`: `auto`, `light`, or `dark`.
  - `showReadingTime`, `showCodeCopyButtons`, etc.: Toggle PaperMod features.
  - `socialIcons`: Footer/home social links (rendered by the theme; home hero partial here does not list them).
- `menu.main`: Navigation items like Posts, Tags, About, Search.

Styling and layout overrides:
- `assets/css/extended/custom.css`: Add or adjust visual styles; this file is concatenated after the theme’s styles.
- `layouts/partials/extend_head.html`: Extra `<head>` tags (fonts, meta). Currently loads the Inter font.
- `layouts/partials/home_info.html`: Custom homepage hero that only shows title and content (no CTA or social links).
- `layouts/partials/templates/schema_json.html`: Overridden to disable JSON-LD for now (avoids build issues). Remove/replace this file later if you want structured data enabled.

## Content Model
- Posts live under `content/posts/`.
- Sections for navigation:
  - `content/posts/_index.md` (list page)
  - `content/tags/_index.md`, `content/categories/_index.md`
  - `content/about/_index.md`
- Search page: `content/search/_index.md` with `layout: search` (PaperMod provides the layout and JS).

## Create A New Post
Use the provided archetype for front matter scaffolding:

```bash
hugo new posts/my-post.md
```

That creates a markdown file with default front matter:

```yaml
---
title: "My Post Title"
date: 2025-01-01T12:00:00Z
draft: true
summary: "One-line summary for lists and SEO"
tags: [tag1, tag2]
categories: [cat]
cover:
  image: ""
  alt: ""
  caption: ""
  relative: true
---
```

Notes:
- Set `draft: false` to publish.
- `summary` controls the excerpt on list pages if present; otherwise Hugo picks a summary.
- `tags`/`categories` enable taxonomy pages.
- `slug` is optional; file path determines the URL by default.

## Using Images
You can add images in two common ways: page bundles (recommended) or global static assets.

1) Page bundle images (recommended for posts)
- Create a folder for your post and use `index.md` inside it:

```
content/posts/my-post/
  index.md
  cover.jpg
  diagram.png
```

- Reference images in the markdown using a relative path:

```md
![Architecture diagram](./diagram.png)
```

- To show a cover image at the top (PaperMod feature), set front matter in `index.md`:

```yaml
cover:
  image: "cover.jpg"   # file placed next to index.md
  alt: "Sunrise over hills"
  caption: "A fresh start"
  relative: true        # keep it true for page-bundle relative path
```

2) Global static images
- Put images under `static/images/` and reference them with absolute paths:

```
static/images/post/diagram.png
```

```md
![Architecture diagram](/images/post/diagram.png)
```

Optional shortcodes
- Hugo’s built-in `figure` shortcode adds captions and attributes:

```md
{{< figure src="./diagram.png" alt="Architecture" caption="High-level flow" >}}
```

Tips
- Keep `markup.highlight.noClasses: false` in `hugo.yaml` for theme-friendly code highlighting.
- Large images: prefer page-bundle relative links; it keeps posts portable and self-contained.
- If a cover image does not render, confirm the file name and that `cover.relative: true` is set when using a page bundle.

## Drafts, Future Posts, and Dates
- Show drafts in dev: `hugo server -D`
- Hide drafts in prod by setting `draft: false`.
- Future-dated content is hidden unless you run with `-F`.

## Deployment Checklist
- Set `baseURL` in `hugo.yaml` to your production URL.
- Build with `hugo --gc --minify` (optionally with `--cacheDir`).
- Serve the `public/` directory with your static host (Netlify, GitHub Pages, Cloudflare Pages, etc.).
- For GitHub Pages under a subpath, set `baseURL` to `https://<user>.github.io/<repo>/`.

## Where To Change Things Quickly
- Site title, menus, social: `hugo.yaml`
- Homepage hero copy: `hugo.yaml` → `params.homeInfoParams`
- Fonts or head tags: `layouts/partials/extend_head.html`
- CSS tweaks: `assets/css/extended/custom.css`
- About page content: `content/about/_index.md`

If you want, I can also add deployment workflows (e.g., GitHub Actions) or re-enable structured data with a safe JSON-LD template using `jsonify`.
