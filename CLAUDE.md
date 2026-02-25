# CLAUDE.md — Orchestrator

## Project Overview

**Orchestrator** is a new project in its initial stage. This file provides guidance for AI assistants working in this repository.

> **Status:** The repository is in its initial setup phase. Update this document as the project architecture, tooling, and conventions are established.

## Repository Structure

```
orchestrator/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files TBD)
```

As the project grows, update this section to reflect the directory layout (e.g., `src/`, `tests/`, `docs/`, config files).

## Getting Started

### Prerequisites

_(To be defined — list required runtimes, package managers, and system dependencies here.)_

### Installation

_(To be defined — add install/setup commands here, e.g., `npm install`, `pip install -r requirements.txt`, etc.)_

### Running the Project

_(To be defined — add commands for starting, building, and running the project.)_

## Development Workflow

### Branching Strategy

- Feature branches follow the pattern: `claude/<description>-<id>`
- Develop on feature branches; do not push directly to `main`.

### Commit Conventions

- Write clear, descriptive commit messages.
- Use imperative mood (e.g., "Add feature" not "Added feature").
- Keep commits focused — one logical change per commit.

### Testing

_(To be defined — add test framework, test commands, and coverage expectations here.)_

### Linting & Formatting

_(To be defined — add linter/formatter configuration and commands here.)_

## Key Conventions

- **Keep it simple:** Avoid over-engineering. Only add complexity when clearly needed.
- **Security first:** Never commit secrets, credentials, or `.env` files.
- **Document as you go:** Update this CLAUDE.md when adding new tools, scripts, or architectural decisions.

## Common Commands

| Task       | Command |
| ---------- | ------- |
| Install    | TBD     |
| Build      | TBD     |
| Test       | TBD     |
| Lint       | TBD     |
| Start/Run  | TBD     |

## Architecture & Design Decisions

_(Record key architectural choices here as they are made, with brief rationale.)_

## Notes for AI Assistants

1. **Read before writing:** Always read existing files before modifying them.
2. **Minimal changes:** Only make changes that are directly requested or clearly necessary.
3. **No guessing:** If requirements are unclear, ask for clarification rather than assuming.
4. **Test your work:** Run tests after making changes (once a test suite is set up).
5. **Update docs:** When adding significant features or changing project structure, update this file.
