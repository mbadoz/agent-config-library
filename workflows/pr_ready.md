---
description: Prepare current branch for Pull Request (Lint, Test, Summary)
---
1. **Health Check**:
   - Run `npm run lint -- --fix` to auto-fix style issues.
   - Run `npm test` (or `npm run test:unit`) to ensure green light.
   
2. **Build Check**:
   - Run `npm run build` to catch compile-time errors.

3. **Git Analysis**:
   - Run `git status`.
   - Run `git diff --stat main..HEAD` to see the scope of changes.

4. **Documentation**:
   - Create/Overwrite `PR_DRAFT.md` with:
     - **Summary**: 3-line breakdown of what was achieved.
     - **Changes**: Bullet points of technical changes.
     - **Impact**: List of affected files.

5. **Completion**:
   - Ask user: "Ready to commit? Give me a message."
