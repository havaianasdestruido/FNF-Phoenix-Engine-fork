# AGENTS.md

Guidance for AI agents working in this repository.

## Git Commits — Conventional Commits (REQUIRED)

ALL git commits MUST follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

Always use the LATEST version of the spec: before committing, fetch it in your sandbox (e.g. `curl -sL https://www.conventionalcommits.org/en/v1.0.0/` or your web-fetch tool) so you follow the current rules, not stale memory.

Format:

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- `feat:` new feature (MINOR in SemVer) · `fix:` bug fix (PATCH)
- Other allowed types: `build:`, `chore:`, `ci:`, `docs:`, `style:`, `refactor:`, `perf:`, `test:`, etc.
- Scope (optional, a noun in parentheses): `feat(parser): add ability to parse arrays`
- Breaking changes: append `!` after type/scope and/or add a `BREAKING CHANGE: <description>` footer (MAJOR)
- Example: `feat(api)!: send an email to the customer when a product is shipped`
