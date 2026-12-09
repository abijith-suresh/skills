# Skills agent brief

This collection turns short request keywords into composable workflows. Requests
such as "implement X", "prove it", or "grill me" trigger skills, and one
sentence can chain them: "implement and open a PR" ends with the PR link.

Skills compose; how agents work for me lives in `how-i-work`.

## Content rules

- `skills/` is canonical. The Astro site reads it at build time. Do not duplicate
  skill content or add per-skill READMEs.
- Directory names and frontmatter `name` values match in lowercase kebab-case.
  Follow the Agent Skills specification.
- Frontmatter includes `name`, `description`, `metadata.summary` and
  `metadata.scope`. Optional `metadata.featured: "true"` curates the site.
- Scope is `personal`, `work`, or `personal work`. Personal means the GitHub
  laptop; work means the separate GitLab and Jira laptop.
- Skills never name a model, provider or harness.
- Attribute adapted skills only through `metadata.author: "<original author>"`.

Status: live and being reorganized, so keep diffs small and focused.

## Sources of Truth

| Fact | Where |
|---|---|
| Product intent | This file |
| Runtime behavior | code + tests |
| Commands & deps | package.json |
| How to work here | `CONTRIBUTING.md` |
| Commit rules | commitlint.config.ts |

Code and tests are the authority; this file never overrides executable truth.
