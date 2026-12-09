This is a server-rendered, content-driven portfolio for professional experience, projects, engineering notes, and a resume.

## Overview

The portfolio application features:
- A responsive home experience.
- Shareable project and blog pages.
- Accessible navigation.
- Dark/light themes.
- An installable offline shell.

## Core Capabilities

- **Home (`/`)** — Profile hero, strengths, metrics, gallery, career timeline, engineering notes, contact links.
- **Projects (`/projects/:slug`)** — Case studies with architecture diagrams and sources.
- **Blog (`/blog`, `/blog/:slug`)** — Registered MDX articles with filtering.
- **Resume** — In-app viewer with HTML/PDF fallback and zoom controls.

## Technology Stack

| Area | Implementation |
|---|---|
| Application | React 19, TypeScript, TanStack Start, TanStack Router |
| Rendering/Bundling | SSR with Vite and Nitro |
| Styling | Tailwind CSS 4, component-local CSS |
| Content | Typed TypeScript data and MDX |
| UI | Radix UI, Lucide, Motion |
