# Nkadankwa’s blog

Source for [my technical blog](https://nkadankwa.github.io/blog/), covering programming, everyday computing and AI.

## Preview a post

Use Hugo Extended. From the repository root, run

```sh
cd nkadankwablog
hugo server -D
```

Open the local URL printed by Hugo. The preview includes drafts. Articles and guides live under `content/`, templates under `layouts/` and images and other static files under `static/`. Site settings are in `hugo.toml`.

## Publishing

The [Pages workflow](.github/workflows/deploy.yml) runs on pushes to `main` or manual dispatch. It builds from `nkadankwablog/` with Hugo Extended, minifies the site and uses the Pages base URL. A local `hugo --minify` from the same directory checks the build before publication.

## Writing and organizing content

The site covers home labs, self-hosting, Linux, automation and practical experiments with AI. Posts are individual articles. Guides have their own list and article templates for longer material.

1. Choose `content/posts/` or `content/guides/` inside `nkadankwablog/`. Use an existing file in that section as a reference for front matter.
2. Give the page a descriptive title and check the categories and tags against existing terms. Matching terms keep related posts together.
3. Put supporting images in `static/images/`. Check their rendered paths in the preview, especially when linking from nested pages.
4. Inspect the article itself, its list card and the relevant category or tag page. Preview narrow and wide layouts before publishing.
5. Run a second build without `-D` to check what will actually appear on the published site.

## Where the layout comes from

| Path inside the site | Purpose |
| --- | --- |
| `layouts/_default/baseof.html` | Shared page structure |
| `layouts/index.html` | Home page |
| `layouts/guides/` | Guide lists and individual guide pages |
| `layouts/partials/post-card.html` | Article summaries used in lists |
| `layouts/partials/taxonomy-pill.html` | Category and tag labels |
| `data/taxonomy-colors.yaml` | Colors assigned to taxonomy terms |
| `layouts/shortcodes/details.html` | Expandable sections inside content |

## Common build issues

**Hugo cannot find the site configuration.** Check the working directory. The Git repository contains the site in a subdirectory alongside separate article tooling in `tools/ai-guides/`.

**Taxonomy color warnings.** The validation partial warns when the same color is assigned more than once. Review the entries in `data/taxonomy-colors.yaml`.

**Links work locally but break on Pages.** The configured site uses the `/blog/` path. Inspect generated URLs for assets that accidentally point to the domain root. The deployment workflow supplies the Pages base URL at build time.
