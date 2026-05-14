# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**moneyguard** is a personal finance and budget tracking application. The repository is in initial setup — no source code exists yet. This file will be updated incrementally as the codebase grows.

## Repository Status

- **Current state**: Empty — only this CLAUDE.md exists
- **GitHub repo**: `issei202031-dotcom/moneyguard`
- **Default branch**: `claude/add-claude-documentation-4pcmc` (initial setup branch)

## Git Workflow

### Branch Naming

Branches follow the pattern `claude/<short-description>-<random-suffix>`, e.g.:
- `claude/add-claude-documentation-WWXAn`
- `claude/add-claude-documentation-4pcmc`

Always develop on the designated feature branch. Never push directly to `main` without explicit permission.

### Commit Messages

- Use imperative mood: "Add feature X", not "Added feature X"
- Keep the subject line under 72 characters
- Focus on the *why*, not just the *what*

### Push Protocol

Always push with tracking:
```
git push -u origin <branch-name>
```

On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

## Expected Project Structure

When development begins, the project is expected to follow a structure similar to:

```
moneyguard/
├── CLAUDE.md               # This file
├── README.md               # User-facing documentation
├── package.json            # (if Node/JS) or pyproject.toml (if Python)
├── src/
│   ├── components/         # UI components (if frontend)
│   ├── models/             # Data models / entities
│   ├── services/           # Business logic
│   └── utils/              # Shared utilities
├── tests/                  # Test files mirroring src/
└── docs/                   # Additional documentation
```

Update this section once the actual structure is established.

## Development Conventions

These conventions should be followed once code exists. If the project deviates from them, update this file to reflect the actual patterns.

### General

- Prefer editing existing files over creating new ones
- Do not add error handling for scenarios that cannot occur
- Do not add unused abstractions or speculative generality
- Write no comments by default; only add one when the *why* is non-obvious
- No multi-paragraph docstrings or multi-line comment blocks

### Code Style

- Follow the language's idiomatic style (e.g., PEP 8 for Python, Prettier defaults for JS/TS)
- Enforce formatting via linter/formatter tooling — do not format manually
- Keep functions small and focused on a single responsibility

### Testing

- Tests live alongside or mirror the structure of source files
- Run the full test suite before committing
- Do not mark a task complete if tests are failing

### Security

- Never commit secrets, API keys, or credentials
- Validate all user input at system boundaries
- Use parameterized queries for any database access
- Follow OWASP Top 10 guidelines

## AI Assistant Instructions

When working in this repository as an AI assistant:

1. **Read before editing** — always read a file before modifying it
2. **Update this file** — when the project structure or conventions change, update CLAUDE.md to reflect reality
3. **Stay on the designated branch** — develop on the branch specified in the session context
4. **Minimal footprint** — only change what the task requires; do not refactor or clean up surrounding code unless asked
5. **Confirm before destructive actions** — deleting files, force-pushing, or dropping data requires explicit user confirmation
6. **Do not create PRs** unless the user explicitly requests one

## Updating This File

As the codebase grows, keep this file current:

- Add the actual tech stack (language, framework, database) once chosen
- Document the real directory structure
- Record any non-obvious conventions or constraints discovered during development
- Note any known gotchas, workarounds, or environment-specific requirements
