# Commit Principles

## The 4-Quadrant Framework

Every commit message should answer four questions:

|              | What you're doing | Why you're doing it |
|--------------|-------------------|---------------------|
| **High-level** | **Intent**: What does this accomplish? | **Context**: Why does the code work the way it does now? |
| **Low-level**  | **Implementation**: How did you accomplish your goal? | **Justification**: Why is this change being made? |

### Intent (What - High-level)

The strategic goal of this commit. What problem does it solve? What feature does it add?

### Context (Why - High-level)

Background information. Why was the previous code written that way? What constraints exist?

### Implementation (What - Low-level)

The tactical details. What specific changes were made to achieve the intent?

### Justification (Why - Low-level)

The reasoning behind the approach. Why this solution over alternatives?

---

## Small & Atomic Principle

### Small

A commit should do **one thing**. This often correlates to fewer lines changed, but scope matters more than size.

**Example**: Renaming a widely-used function may touch hundreds of lines, but its constrained scope makes it simple to explain and review.

### Atomic

A commit should be a **stable, independent unit**. The repository should build, pass tests, and function if rolled back to that exact commit.

**Why this matters**:
- Enables `git bisect` for bug hunting
- Allows safe rollbacks
- Makes code review manageable

---

## Why This Matters: git bisect & git blame

### git bisect

Binary search through commits to find where a bug was introduced.

```bash
git bisect start
git bisect bad          # current commit is broken
git bisect good abc123  # this older commit worked
# Git checks out middle commit, you test, mark good/bad
# Repeat until the breaking commit is found
```

**Requires atomic commits**: If commits don't build independently, bisect fails.

**Requires small commits**: Large commits make it hard to identify the exact cause.

### git blame

Shows which commit last modified each line.

```bash
git blame -s my-file.py
```

Use commit messages to understand **why** code was written, not just when.

---

## Narrative Structure

A series of commits tells a story. Structure them deliberately:

| DO | DON'T |
|----|-------|
| Stick to one concept per branch | Jump between unrelated topics |
| Add feature commit after its setup refactor | Mix refactoring with features |
| Treat commits as building blocks: bugfix, refactor, feature | Mix multiple types in one commit |
| Fix typos in the same commit as the original change | Create separate "fix typo" commits |
