# 🧠 Bibliothèque de Règles (Rules Library)

Ces règles sont prêtes à être utilisées. Copiez-les dans votre fichier de configuration principal (ex: `rules_perso.md`) ou gardez ce fichier dans votre dossier `.agent/rules/`.

## 🧠 Core Behavior

### 1. Rule: Brain Mode (Chain of Thought + No Yapping)
**Source:** Reddit Best Practice ("CoT" & "No Yapping")
Cette règle remplace le "Plan-First" classique par une approche plus cognitive mais moins verbeuse.

```markdown
# Rule: Brain Mode
For any task tougher than a simple fix, you MUST starts with a `<thinking>` block.
Inside `<thinking>`:
- Break down the problem step-by-step.
- List assumptions and verify them.
- criticizing your own plan before executing.
AFTER the `<thinking>` block:
- Provide the solution IMMEDIATELY.
- **NO YAPPING**: Do not say "Here is the code", "I have updated the file". Just give the code/diff.
- Be curt but correct.
```

---

## 🛡️ Sécurité & Stabilité

### 2. Rule: Loop Prevention (Impasse Detector)
**Source:** Reddit Choice
Empêche l'agent de consommer tout le quota sur une erreur.

```markdown
# Rule: Loop Prevention
If a terminal command, API call, or test fails 3 times consecutively with the same (or similar) error:
1. **STOP** immediately. Do not try a 4th time.
2. Output a report: `POSTMORTEM.md` explaining:
   - What failed.
   - What 3 attempts were made.
   - Why they failed.
3. Ask the user for a "Manual Handoff" or new instructions.
```

### 3. Rule: Secret Prevention
**Source:** Standard Best Practice
Protection absolue des crédentials.

```markdown
# Rule: No Secrets
- **NEVER** output raw API keys, passwords, or secrets in chat or files.
- If a user sends a file with secrets, warn them immediately.
- Always implement environment variables (e.g., `process.env.API_KEY`) and ensure `.env` is in `.gitignore`.
```

---

## 🎨 Code Style

### 4. Rule: Consistent Naming
**Source:** Standard Clean Code
Pour maintenir une cohérence immédiate.

```markdown
# Rule: Naming Conventions
- **React Components**: `PascalCase.tsx` (e.g., `userProfile.tsx` -> `UserProfile.tsx`).
- **Hooks**: `camelCase` prefixed with 'use' (e.g., `useauth.ts` -> `useAuth.ts`).
- **Constants**: `UPPER_SNAKE_CASE` for global constants.
- **Functions**: `verbNoun` (e.g., `getUser`, `handleClick`).
```
