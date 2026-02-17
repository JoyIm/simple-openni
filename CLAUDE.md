# CLAUDE.md - AI Assistant Guide for simple-openni

## Project Overview

**simple-openni** is a new/empty repository. This file establishes foundational conventions and guidelines for AI assistants working on this codebase.

> **Note:** This repository is in its initial state with no existing code. Update this document as the project evolves.

## Repository Structure

```
simple-openni/
├── CLAUDE.md          # This file - AI assistant guidelines
└── .git/              # Git configuration
```

## Development Workflow

### Branch Strategy
- Development branches follow the pattern: `claude/<description>-<session-id>`
- Always commit and push to the assigned feature branch
- Never push directly to `main` without explicit permission

### Git Conventions
- Write clear, descriptive commit messages
- Use conventional commit format when applicable: `type: description`
  - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `build`
- Keep commits focused and atomic

### Code Style
- Follow language-specific best practices as the project takes shape
- Prefer simplicity and readability over cleverness
- Add comments only where logic is non-obvious

## Build & Test

> **Status:** No build system or tests configured yet. Update this section when tooling is added.

## Key Conventions for AI Assistants

1. **Read before writing** - Always read existing files before modifying them
2. **Minimal changes** - Only make changes that are directly requested
3. **No over-engineering** - Keep solutions simple and focused on the current task
4. **Security first** - Never commit secrets, credentials, or sensitive data
5. **Update this file** - Keep CLAUDE.md current as the project evolves
