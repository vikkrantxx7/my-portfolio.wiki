## Content Organization

All portfolio content is typed and centralized in `src/content/`. 

### Key Directories

- `src/content/data.ts`: Profile data, snapshot, experience, and project summaries.
- `src/content/site.ts`: Site identity, metadata, and origin configuration.
- `src/content/blog/`: Registered MDX blog articles.
- `src/content/case-studies/`: MDX case studies.

### Validation

Content is guarded by validators (e.g., `validateContent()`, `validateMdxCaseStudy()`) which are executed as part of the `bun run test` suite to ensure data integrity and uniqueness.
