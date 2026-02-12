# ⚡ Bibliothèque de Workflows (Workflows Library)

Ces workflows automatisent des tâches complexes. Copiez le contenu YAML/Markdown dans des fichiers séparés dans `.agent/workflows/` (ex: `pr-ready.md`).

---

## 🚀 DevOps & Git Quality

### 1. Workflow `/pr-ready`
**Status:** **Validé** - Le standard pour des PRs propres.
**Description:** Nettoie, teste, et prépare le résume de la PR.

```markdown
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
```

### 2. Workflow `/hotfix`
**Status:** **Validé** - Pour les urgences.
**Description:** Crée une branche dédiée et isole le fix.

```markdown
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
```

---

## 🎨 UI & Project Understanding

### 3. Workflow `/verify-ui`
**Status:** **Validé** - Utilise les capacités visuelles de l'agent.
**Description:** Vérifie le rendu visuel sans intervention humaine.

```markdown
---
description: Visual verification of UI components
---
1. **Setup**: Check if dev server is running (port 3000/5173). If not, start it.
2. **Navigation**: Open browser to the local URL.
3. **Capture**: 
   - Navigate to the route modified.
   - Wait 2 seconds for hydration.
   - Take a screenshot `verification_snapshot.png`.
4. **Analysis**:
   - Compare screenshot with expectation (based on user request).
   - Check for: Broken images, text overflow, misalignment.
5. **Report**: Return the screenshot to the user.
```

### 4. Workflow `/onboarding-project`
**Status:** **Validé** - Idéal pour démarrer.
**Description:** Scan complet du projet pour contexte immédiat.

```markdown
---
description: Deep dive analysis of a new project
---
1. **Structure Scan**: Run `tree -L 2 --gitignore` (or list directories).
2. **Tech Stack**: Read `package.json` dependencies and `devDependency`.
3. **Entry Points**: Locate `index.ts`, `App.tsx`, or `server.js`.
4. **Diagram**: Generate a Mermaid flowchart of the data flow found in the main entry point.
5. **Output**: Write `ONBOARDING_NOTES.md` with the findings.
```
