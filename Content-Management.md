## Content Model

The site is driven by typed local content, not a database or backend API.

- `src/content/data.ts`: Typed portfolio data (profile, snapshots, experience, projects, skills, lab).
- `src/content/site.ts`: Site identity, URLs, page titles/descriptions.
- `src/content/case-studies/`: MDX case-study bodies.
- `src/content/blog/`: MDX blog articles.

Content is validated by `validateContent()` in `src/content/validate.ts`, which ensures data consistency, uniqueness, and completeness. Content tests ensure these validators pass.

## Template Customization

Follow the rebranding checklist in [TEMPLATE.md](https://github.com/vikkrantxx7/my-portfolio/blob/main/TEMPLATE.md):

1. **Identity**: Update `src/content/data.ts` and `src/content/site.ts`.
2. **Assets**: Replace `public/resume.pdf`, icons in `public/`, and `src/assets/og-banner.jpg`.
3. **Styles**: Update brand colours and fonts in `src/styles.css`.
4. **Case Studies**: Follow the MDX workflow described in `TEMPLATE.md` to add new case studies.
5. **Resume**: Keep `src/content/data.ts` and `public/resume.html` in sync. Run `src/content/resume.test.ts`.
