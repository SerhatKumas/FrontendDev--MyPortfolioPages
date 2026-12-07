# Architecture

This edition uses React and TypeScript for the portfolio UI. React Router serves six routes. The same route components render into static HTML at build time and hydrate in the browser for navigation and interactions.

| Source | Responsibility |
| --- | --- |
| [`src/App.tsx`](../src/App.tsx) | Route components, the shared layout, and the contact section |
| [`src/pages/`](../src/pages/) | About, services, projects, experience, ventures, home, and the 404 view |
| [`src/sections/`](../src/sections/) | Homepage sections and shared contact and education content |
| [`src/data/`](../src/data/) | Profile, projects, services, work history, and venture details |
| [`src/components/Navbar.tsx`](../src/components/Navbar.tsx) | Desktop navigation and a native mobile dialog with keyboard focus management |
| [`src/seo.ts`](../src/seo.ts) | Canonical routes, page metadata, and JSON-LD |
| [`src/entry-server.tsx`](../src/entry-server.tsx) and [`scripts/prerender.mjs`](../scripts/prerender.mjs) | Static HTML generation, the sitemap, and crawler rules |
| [`public/`](../public/) | The downloadable CV, preview image, and page assets |

## Editing content

- Edit [`src/data/profile.ts`](../src/data/profile.ts) for the professional identity and biography.
- Edit [`src/data/ventures.ts`](../src/data/ventures.ts) for Gray Angle LLC and CodeWaft. The homepage and Ventures page share this data.
- Edit [`src/data/projects.ts`](../src/data/projects.ts) for featured project copy, images, and repository links.
- Keep canonical URLs, page descriptions, and structured data aligned with visible copy when changing [`src/seo.ts`](../src/seo.ts).

Run `npm run build` and `npm run check:seo` after changing routes or metadata. See the [deployment guide](DEPLOYMENT.md) for how to inspect the generated site.
