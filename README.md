# blog.hoannv46.net

Personal engineering blog built with [Zola](https://www.getzola.org/) + [tabi](https://github.com/welpo/tabi) (bilingual `EN` default + `VI` optional).

## Local Preview

```bash
zola serve
# Open http://127.0.0.1:1111
```

## Writing a New Post

1. Create a folder under `content/blog/<slug>/`:
   - English (default, lives at `/blog/<slug>/`): `content/blog/<slug>/index.md`
   - Vietnamese (optional, lives at `/vi/blog/<slug>/`): `content/blog/<slug>/index.vi.md`
2. Front matter template:

```toml
+++
title = "Your Technical Title"
date = 2026-12-10
description = "Concise 1-2 sentence summary for SEO and social previews."

[taxonomies]
tags = ["rust", "storage", "ruststor"]

[extra]
toc = true
# Enable Mermaid diagrams only on posts that use them:
# mermaid = true
# Set canonical_url ONLY when cross-posting an article originally published elsewhere:
# canonical_url = "https://ruststor.com/blog/original-post/"
+++
```

## Deploying on Cloudflare Pages

1. Push this repository to GitHub (make sure submodules are pushed/accessible).
2. In **Cloudflare Pages** → **Create application** → **Connect to Git**:
   - **Build command:** `zola build`
   - **Build output directory:** `public`
   - **Environment variable:** `ZOLA_VERSION` = `0.23.6`
3. Attach custom domain: `blog.hoannv46.net`.
