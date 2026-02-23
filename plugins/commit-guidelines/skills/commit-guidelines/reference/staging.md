# Hunk-Based Staging

## Why Hunk Staging?

A single file often contains multiple logical changes. File-level staging (`git add file.py`) forces all changes into one commit, violating the Small & Atomic principle.

Hunk-based staging allows committing each logical change separately.

---

## Workflow

1. **Review changes**
   ```bash
   git diff
   ```
   Identify hunks and their order. Plan which belong to this commit.

2. **Stage selectively**
   ```bash
   echo -e "y\nn\ny\n" | git add -p
   ```
   - `y` = stage this hunk
   - `n` = skip this hunk

3. **Verify**
   ```bash
   git diff --staged    # what will be committed
   git diff             # what remains unstaged
   ```

4. **Commit**
   ```bash
   git commit -m "feat(scope): description"
   ```

5. **Repeat** for remaining changes

---

## Example

File has two unrelated changes (2 hunks):
- Hunk 1: Bug fix
- Hunk 2: New feature

Stage only the bug fix:

```bash
echo -e "y\nn\n" | git add -p path/to/file.py
git commit -m "fix(validation): check email format"
```

Then stage and commit the feature:

```bash
echo -e "y\n" | git add -p path/to/file.py
git commit -m "feat(user): add display name field"
```

---

## Tips

- Always run `git diff` first to understand hunk order
- One logical change per commit
- Verify with `git diff --staged` before committing
