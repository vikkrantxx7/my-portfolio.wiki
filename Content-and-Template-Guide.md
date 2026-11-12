## Rebranding

Update these files:
- `src/content/data.ts`: Profile and content data.
- `src/content/site.ts`: Site identity (canonical URLs, sitemap).
- `public/`: Replace resume, icons, and update `robots.txt`.

## Authoring Case Studies

1. Register summary/data in `src/content/case-studies.ts`.
2. Create `src/content/case-studies/<slug>.mdx`.
3. Register MDX body in `src/content/case-study-bodies.ts`.
4. Validate with `bun run test`.
