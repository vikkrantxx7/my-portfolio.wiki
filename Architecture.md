## Architecture

The portfolio uses a server-rendered, typed, content-driven architecture based on React 19 and TanStack Start.

## Content Pipeline

Content is defined as typed TypeScript data and MDX.

```mermaid
flowchart LR
  A[Data/MDX] --> B[Vite/Nitro]
  B --> C[SSR Output]
```

## Key Design Decisions

- **No Database**: Content is centralized in `src/content/`.
- **File-based Routing**: Using TanStack Router for history-aware navigation.
- **SSR with Nitro**: Improves performance and SEO.
