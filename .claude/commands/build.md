---
description: Build, review and commit the next vertical slice
---

1. Read `docs/SPEC.md` and `docs/HANDOFF.md`. If the spec is missing or not approved, stop and point to `/idea`.
2. Take the next unfinished slice. Only that one.
3. Run `engineer`, plus `ui-ux-designer` if the slice has UI.
4. Run tests and build. Fix failures. If there is nothing to run, say so.
5. Run `git status` and `git diff`, then give `qa-security-reviewer` the changed paths (including new files) and the diff. Fix findings and re-review until PASS.
6. Update `docs/HANDOFF.md`.
7. Commit with a clear message. Don't push without asking.
8. Report in 5 bullets and remind the Owner to run `/clear`.
