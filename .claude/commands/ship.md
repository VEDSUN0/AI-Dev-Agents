---
description: Full pre-launch audit and readiness report
---

1. Run tests and build. Note anything that fails or is missing.
2. List tracked files with `git ls-files`, then run `qa-security-reviewer` for a full audit: bugs, secrets, personal paths and emails, and missing or outdated docs. For a large project, review it in batches.
3. Report readiness in 5 bullets: ready or not, blockers, checks run, what was not checked, next step.

Don't push, publish or deploy without asking.
