## System Architecture

The site uses a content-driven, server-rendered React architecture. 

```mermaid
flowchart LR
  Content[src/content] --> Routes[TanStack Router]
  Routes --> Widgets[Page Widgets]
  Widgets --> SSR[SSR HTML]
  SSR --> Vite[Vite + Nitro]
  Vite --> Build[Client/Server Assets]
```

### Core Technologies

- **Framework:** React 19, TypeScript.
- **Routing/SSR:** TanStack Start, TanStack Router, Nitro.
- **Styling:** Tailwind CSS 4, component-local CSS.
- **Content:** MDX (remark-mdx-frontmatter, rehype-pretty-code).

See the [[Technical guide|https://github.com/vikkrantxx7/my-portfolio/blob/main/docs/technical-guide.md]] for detailed pipeline documentation.
