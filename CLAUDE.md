# CLAUDE.md - AI Assistant Guide for Spanish_Moss

This document provides guidance for AI assistants working with this repository.

## Repository Overview

**Spanish_Moss** is a new project repository. This file will be updated as the codebase evolves.

### Current State
- Initial repository setup with README.md
- No application code, tests, or build system configured yet

## Project Structure

```
Spanish_Moss/
├── README.md          # Project description and documentation
├── CLAUDE.md          # This file - AI assistant guidelines
└── (future code)      # Project structure TBD
```

## Development Guidelines

### Git Workflow

1. **Branch Naming**: Feature branches should follow the pattern `feature/<description>` or use assigned Claude branches (`claude/<session-id>`)
2. **Commits**: Write clear, descriptive commit messages in imperative mood
3. **Main Branch**: Keep the main branch stable; develop on feature branches

### Code Conventions

When code is added to this repository, follow these principles:

1. **Simplicity**: Prefer simple, readable solutions over clever ones
2. **Documentation**: Add comments only where logic isn't self-evident
3. **Testing**: Include tests for new functionality
4. **Security**: Avoid introducing OWASP top 10 vulnerabilities

### File Organization

As the project grows:
- Group related files in meaningful directories
- Keep configuration files at the root level
- Separate source code from tests and documentation

## Commands Reference

### Common Tasks

```bash
# Check repository status
git status

# View recent commits
git log --oneline -10
```

*(Additional commands will be documented as the project develops)*

## AI Assistant Instructions

### When Working on This Repository

1. **Read before editing**: Always read existing files before proposing changes
2. **Stay focused**: Only make changes that are directly requested
3. **Avoid over-engineering**: Keep solutions minimal and appropriate
4. **Preserve existing patterns**: Follow established conventions in the codebase
5. **Test changes**: Verify modifications work correctly before committing

### What to Avoid

- Don't add unnecessary features or "improvements"
- Don't refactor code unless specifically requested
- Don't create files unless absolutely necessary
- Don't guess at project requirements - ask if unclear

## Updating This File

This CLAUDE.md should be updated when:
- New project structure is established
- Build/test systems are added
- Development workflows change
- New conventions are adopted

---
*Last updated: 2026-01-06*
