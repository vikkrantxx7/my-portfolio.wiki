## System Design

The portfolio uses a modern, server-side rendered approach powered by TanStack Start and Vite.

### Core Components

- **Router**: TanStack Router handles client-side and server-side routing.
- **Styling**: Tailwind CSS is used for utility-first styling, with Radix UI providing accessible primitives.
- **Content**: MDX allows for rich content creation, used for case studies and blog posts.
- **State Management**: TanStack Query manages asynchronous server state.

```mermaid
flowchart TD
  Client --> Router[TanStack Router]
  Router --> Server[TanStack Start Server]
  Server --> UI[React Components]
  UI --> Content[MDX Content]
```
