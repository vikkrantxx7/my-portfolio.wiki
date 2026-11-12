## System Design

This is a static-content application utilizing [TanStack Start]((tanstack.com/redacted) for server-side rendering and file-based routing.

```mermaid
flowchart TD
  A[src/content - Data/MDX] --> B[TanStack Routes]
  B --> C[Page Widgets]
  C --> D[Shared UI/Features]
  D --> E[Vite + Nitro Build]
```

The content model is typed in TypeScript. SSR renders the shell and page content; client hydration enables interactive features (theme, audio, search).

## Content Pipeline

Content is authored in `src/content/`. Typed data (`data.ts`) defines the portfolio structure, while MDX files (`case-studies/`, `blog/`) provide long-form content. Build-time validation ensures data integrity, slug uniqueness, and valid artwork mappings.
