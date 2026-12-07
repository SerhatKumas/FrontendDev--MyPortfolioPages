# Build and deployment

Run the following commands from `MyPortfolioPage-2026-3`:

```bash
npm ci
npm run build
npm run check:seo
npm run preview
```

The build writes the site to `dist/`. It includes the homepage, five subpages with their own `index.html` files, a custom `404.html`, `sitemap.xml`, `robots.txt`, and the browser assets. The SEO check verifies the route titles, descriptions, canonicals, preview image, structured data, and 404 directives.

## Production

The canonical address in [`src/seo.ts`](../src/seo.ts) is `https://serhatkumas.github.io`. Production publishes from the [standalone portfolio repository](https://github.com/SerhatKumas/serhatkumas.github.io). Its workflow builds and validates `dist/` on updates to `main` and publishes the artifact to GitHub Pages.

The [workflow copy](../.github/workflows/deploy.yml) in this archived edition sits inside a project subfolder. GitHub Actions reads workflows from the collection repository’s root, so this copy serves as a record of the production setup. Use the standalone repository for publishing changes to the canonical site.

The app assumes that it is served from the root of its origin. A deployment under a repository subpath would need corresponding changes to Vite’s base path, React Router’s basename, public asset URLs, canonical URLs, and the SEO checks.

## Verify after publishing

1. Open the homepage and the direct URLs for About, Projects, and Ventures.
2. Check that `/robots.txt` and `/sitemap.xml` resolve and that a missing path returns a 404.
3. In Google Search Console, submit `https://serhatkumas.github.io/sitemap.xml` and inspect the homepage and About page.
