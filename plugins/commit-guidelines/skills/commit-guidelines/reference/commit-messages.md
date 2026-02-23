# Commit Messages

Follow Conventional Commits specification.

Write in the language used in conversation.

---

## 4-Quadrant Framework for Body

Use this framework to identify what to include in your commit body.
**Focus on "Why"** — the "What" is often clear from the diff and subject line.

|              | What | Why |
|--------------|------|-----|
| **High-level** | Intent: What does this accomplish? | Context: Background information |
| **Low-level**  | Implementation: How was it done? | Justification: Why this approach? |

Not all quadrants need to be filled. Prioritize information that isn't obvious from the code itself.

---

## Examples

### feat

```
feat: implement JWT-based authentication

Add login endpoint and token validation middleware.
Tokens expire after 24 hours to balance security and UX.
```

### fix

```
fix: correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation.
Previously, local timezone caused dates to shift by one day
for users in negative UTC offsets.
```

### refactor

```
refactor: extract shared validation helpers

Move duplicate email/phone validation into shared module.
Prepares for upcoming user profile feature.
```

---

## Bad Examples

### No context

```
fix: fixed the bug
```

**Better**: Explain what bug and why it happened.

### Multiple changes

```
fix: fixed login and updated styles and added new API
```

**Better**: Split into separate commits.
