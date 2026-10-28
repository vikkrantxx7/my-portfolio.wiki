## System Design
The project is built on TanStack Start for SSR, routing, and data management.

## Project Structure
- `/src/components`: UI components.
- `/src/content`: Content data, types, and validation.
- `/src/features`: Feature-specific logic.
- `/src/routes`: Route definitions.
- `/src/widgets`: Reusable widgets.

```mermaid
flowchart LR
  A[TanStack Router] --> B[Components]
  B --> C[Widgets]
  B --> D[Features]
```
