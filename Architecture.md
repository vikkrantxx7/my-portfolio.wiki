## System Design

The project uses a server-rendered, content-driven architecture built for performance and maintainability. It leverages TanStack Start for server-side rendering (SSR) and routing, and Vite for bundling.

### Core Components

- **TanStack Start/Router:** Handles routing and SSR, ensuring browser-history-aware navigation.
- **Content Pipeline:** Typed TypeScript data and MDX content, compiled with shared Vite/Vitest options.
- **UI Layer:** Composed of Radix UI primitives, styled with Tailwind CSS 4.
- **Data Handling:** React Query for client-side state, TanStack Form for interactive forms.

### Content Management

Content is centralized in `src/content/`. The system does not use a database, preferring typed TypeScript files and MDX for portability and simplicity.

```mermaid
flowchart LR
  MDX[MDX/TypeScript] --> Pipeline[Vite/Nitro] --> SSR[SSR/Static Site]
```
