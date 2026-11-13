## MDX and Typed Content Integration

The site leverages typed TypeScript data for structured portfolio information and MDX for long-form case studies and blog articles. 

- **Typed Data**: Defined in `src/content/types.ts` and exported via `src/content/data.ts`.
- **MDX Registration**: Case studies and blog posts are explicitly registered to ensure metadata consistency.
- **Compilation**: `mdx.config.ts` ensures consistent MDX compilation for both production builds and Vitest unit tests.
