## System Design

The portfolio is a static-content, server-rendered application. React components render typed content; TanStack Start provides server rendering and file-based routing; Vite and Nitro build the server and client output.

```mermaid
flowchart TD
  A[src/content] --> B[TanStack Router]
  B --> C[Page Widgets]
  B --> D[Shared UI/Features]
  C --> E[SSR HTML/Client]
  D --> E
  E --> F[Vite + Nitro]
  F --> G[Client Assets/Server Output]
```

## Technology Stack

| Area | Implementation |
|---|---|
| Application | React 19, TypeScript, TanStack Start, TanStack Router |
| Rendering/Bundling | SSR with Vite and Nitro |
| Styling | Tailwind CSS 4, CSS variables |
| Content | Typed TypeScript data + MDX |
| UI | Radix UI, Lucide, Motion |
| Quality/CI | Biome, Bun, GitHub Actions |

See [technical-guide.md](https://github.com/vikkrantxx7/my-portfolio/blob/main/docs/technical-guide.md) for detailed routing, content pipelines, and feature behavior.
