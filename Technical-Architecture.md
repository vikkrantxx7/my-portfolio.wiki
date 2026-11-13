## System Design

This application is a static-content portfolio built with React 19, TypeScript, TanStack Start, and TanStack Router, utilizing SSR and Vite for bundling. It does not have a database or runtime API dependency.

```mermaid
flowchart LR
  Content[Content] --> Routes[Routes]
  Routes --> Widgets[Widgets]
  Widgets --> Shell[Shell]
  Shell --> Build[Build]
```

## Key Design Decisions

- **Content-First**: Typed data centralized in `src/content/`.
- **Static-Rendering**: Server-rendered output for SEO and performance.
- **Component-Local Styling**: CSS co-located with components for better maintenance.
