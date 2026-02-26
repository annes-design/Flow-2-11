# CLAUDE.md

This file provides guidance for AI assistants working with the Flow repository.

## Project Overview

**Flow** is a project in its initial setup phase. The repository is currently minimal and awaiting source code and infrastructure.

- **Repository**: Flow-2-11
- **Primary branch**: `master`
- **Author**: annes-design

## Repository Structure

```
Flow-2-11/
├── CLAUDE.md        # AI assistant guidance (this file)
└── README.md        # Project overview
```

The repository is newly initialized. No source code, build tooling, or dependency management has been configured yet.

## Current State

- No programming language or framework has been chosen
- No package manager or dependency files exist (no package.json, requirements.txt, etc.)
- No build system is configured
- No tests or test framework are set up
- No linting or formatting rules are in place
- No CI/CD pipelines are configured
- No Docker or containerization setup exists

## Development Guidelines

### Git Workflow

- **Branch naming**: Feature branches use descriptive names off `master`
- **Commit messages**: Use clear, concise messages in imperative mood (e.g., "Add authentication module", "Fix routing bug")
- Always commit with meaningful messages that explain *why*, not just *what*

### General Conventions

When adding code to this project, follow these principles:

1. **Keep it simple** — avoid over-engineering; add only what is needed
2. **Document as you go** — update this CLAUDE.md when adding new tooling, frameworks, or significant architecture
3. **Prefer standard tooling** — use well-established libraries and frameworks appropriate to the chosen language/ecosystem
4. **Write tests** — add test coverage as source code is introduced
5. **Secure by default** — follow OWASP best practices; validate inputs at system boundaries

### Updating This File

As the project evolves, update this file to reflect:
- Chosen language/framework and project structure
- Build, test, and lint commands
- Environment setup instructions
- Architecture decisions and key patterns
- Deployment procedures
