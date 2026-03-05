# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Simon-GR** is a new, empty repository initialized with a single README. No language, framework, or tooling has been committed yet. This file will be updated as the project evolves.

## Current State

| Item | Status |
|------|--------|
| Language / Framework | Not yet determined |
| Package manager | Not yet determined |
| Tests | None |
| CI/CD | None |
| Docker | None |
| Database | None |

## Development Branch Conventions

- Active Claude sessions develop on branches prefixed with `claude/`
- The main branch is `master`
- Branch names follow the pattern: `claude/<task-slug>-<session-id>`

## Git Workflow

1. **Never push directly to `master`** without explicit permission.
2. Create a feature branch from the current base branch.
3. Commit with clear, descriptive messages.
4. Push with: `git push -u origin <branch-name>`
5. Open a pull request for review before merging.

### Commit message style

```
<type>: <short summary>

<optional body explaining why, not what>
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

## Adding a New Technology Stack

When a language or framework is chosen, update this file with:

- **Build commands** (`install`, `build`, `start`, `test`)
- **Directory layout** and what lives where
- **Lint / format** commands and configuration files
- **Environment variables** and how to obtain them (`.env.example`)
- **Database migrations** (if applicable)

## General Conventions for AI Assistants

- Read existing files before editing them.
- Prefer editing existing files over creating new ones.
- Keep changes minimal and focused on the task at hand.
- Do not add speculative features, extra error handling, or future-proof abstractions unless explicitly asked.
- Do not commit secrets, credentials, or environment files.
- Confirm with the user before taking irreversible or high-blast-radius actions (force-push, branch deletion, dropping data, etc.).
- When uncertain about requirements, ask rather than assume.
