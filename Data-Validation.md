## Content Validation

To ensure integrity, `src/content/validate.ts` includes robust validators:

- **Project Integrity**: Checks slug uniqueness, repository references, and diagram edge targets.
- **Frontmatter Validation**: Ensures MDX files for blog and case studies have required metadata (titles, dates, descriptions).
- **Content Tests**: `src/content/content.test.ts` runs these validators, causing test failures if content is invalid or violates constraints (e.g., leaking personal info).
