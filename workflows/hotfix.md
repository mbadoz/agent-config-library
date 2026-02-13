---
description: Emergency Hotfix Protocol
---
1. **Context**: Ask user "What is the critical bug?"
2. **Isolation**:
   - Run `git fetch origin`.
   - Run `git checkout main` (or `master`).
   - Run `git pull`.
   - Run `git checkout -b hotfix/timestamp-bug-name`.
3. **Diagnosis**:
   - Ask user for the *exact* file causing the issue.
   - Create a reproduction test case in `tests/repro/hotfix.test.ts`.
   - Run this test to CONFIRM failure (Red state).
4. **Fix Loop**:
   - Ask user for permission to attempt fix.
