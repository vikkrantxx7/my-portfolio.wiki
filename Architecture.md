## High-level Architecture
This application is a static-content-oriented portfolio using a server-side rendered (SSR) architecture via TanStack Start and Nitro.

Key technologies include:
- **Framework**: React 19, TypeScript
- **Routing**: TanStack Router (file-based)
- **Bundling/SSR**: Vite and Nitro
- **Styling**: Tailwind CSS 4

The application renders typed content from `src/content/`. For full details on the content pipeline, routing, and deployment, see the [[Technical-Guide|Architecture]].

## Project Structure
- `src/routes/`: Root shell, home, project/blog pages, sitemap.
- `src/content/`: Portfolio data, site identity, and MDX registries.
- `src/features/`: Behavior-driven interactions.
- `src/widgets/`: Composed experiences for page sections.
- `src/shared/`: Reusable UI primitives and utilities.
