---
name: commit-guidelines
description: Guidelines for writing meaningful commit messages and splitting changes into logical units. Must use when preparing or creating commits.
---

# Commit Guidelines

## Workflow

1. Review changes with `git status` and `git diff`
2. Split into logical units using hunk-based staging
   - See [reference/staging.md](reference/staging.md)
3. Write commit message using the 4-quadrant framework
   - See [reference/principles.md](reference/principles.md)

## Key Principles

- **Small**: One logical change per commit
- **Atomic**: Each commit builds and passes tests independently

Details: [reference/principles.md](reference/principles.md)

## Commit Message

Write messages that explain **what** and **why**.

Examples: [reference/commit-messages.md](reference/commit-messages.md)
