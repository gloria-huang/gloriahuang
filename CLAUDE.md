# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** gloriahuang
**Current state:** Early-stage / empty starter repository. Only a `README.md` exists. No source code, frameworks, tests, or tooling have been added yet.

When development begins, update this file to reflect the actual stack, structure, and conventions chosen.

---

## Current Structure

```
gloriahuang/
├── README.md       # Project name placeholder
└── CLAUDE.md       # This file
```

---

## Git Workflow

### Branching convention
- `master` — stable, production-ready code
- Feature branches — use descriptive names: `feature/<short-description>`
- Bug fix branches — `fix/<short-description>`
- AI-assisted branches — `claude/<task-id>`

### Commit messages
Write clear, imperative-mood commit messages:
```
Add user authentication module
Fix null pointer in payment handler
Refactor database connection pooling
```

Keep the subject line under 72 characters. Add a blank line and body for non-trivial changes explaining *why*, not just *what*.

### Push procedure
```bash
git push -u origin <branch-name>
```

Never force-push to `master`. Open a pull request for all changes targeting `master`.

---

## Development Setup

> No tooling has been configured yet. Update this section once a language/framework is chosen.

Typical first steps when bootstrapping a new project in this repo:

1. Choose a language and initialize the project (e.g., `npm init`, `cargo init`, `poetry init`).
2. Add a `.gitignore` appropriate to the language/framework.
3. Configure a linter and formatter.
4. Set up a test framework and add a smoke test.
5. Document build and run commands below.

### Commands (to be filled in)

| Purpose | Command |
|---------|---------|
| Install dependencies | _TBD_ |
| Run development server | _TBD_ |
| Run tests | _TBD_ |
| Lint | _TBD_ |
| Build | _TBD_ |

---

## Conventions (to be established)

Once a stack is chosen, document decisions here:

- **Language version** — e.g., Node 20, Python 3.12, Rust 1.78
- **Formatter** — e.g., Prettier, Black, rustfmt
- **Linter** — e.g., ESLint, Ruff, Clippy
- **Test framework** — e.g., Jest, pytest, cargo test
- **Style guide** — link or describe naming conventions, file organization, etc.

---

## For AI Assistants

- This repository has no source code yet. Do not assume any framework or language is in use.
- Before writing code, confirm the intended language/stack with the user if it is not specified.
- When adding files, also update the structure section of this document.
- Prefer editing existing files over creating new ones.
- Do not add unnecessary boilerplate, comments, or features beyond what is explicitly requested.
- After establishing a tech stack, update the "Development Setup" and "Conventions" sections above.
