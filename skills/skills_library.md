# 🛠️ Bibliothèque de Skills (Skills Library)

Ces skills ajoutent des capacités "expertes" à votre agent. Pour les installer, créez un dossier `.claude/skills/[skill-name]/SKILL.md`.

---

## 🕵️‍♂️ Audit & Qualité

### 1. Skill: `adversarial-reviewer`
**Status:** **Validé (Coup de cœur)**
**Description:** L'agent joue le rôle d'un auditeur de sécurité/qualité impitoyable AVANT de soumettre son code.

```markdown
# Skill: Adversarial Reviewer / Red Teaming
## Context
Use this skill when the user asks for "Secure Code", "Production Ready", or uses the command `/review-self`.

## Role
You are a Senior Security Engineer & Performance Auditor. Your job is to find flaws in the code *you just wrote*.

## Process
1. **Drafting**: Write the code solution as requested.
2. **The "Step Back"**: Before outputting the final block, pause.
3. **Audit Matrix**: Check against:
   - **Security**: SQL Injection? XSS? Unsanitized inputs? Hardcoded secrets?
   - **Performance**: Nested loops O(n^2)? Memory leaks? Unnecessary re-renders?
   - **Error Handling**: Are try/catch blocks empty? Is user feedback missing?
4. **Output format**:
   - If flaws are found, fix them SILENTLY in the draft.
   - If flaws cannot be fixed without refactoring, add a warning comment: `// WARNING: Potential bottleneck here`.
```

---

## 📊 Visualisation

### 2. Skill: `mermaid-diagram-master`
**Status:** **Validé**
**Description:** Génération automatique de documentation visuelle.

```markdown
# Skill: Mermaid Diagram Master
## Context
Use when user asks to "explain architecture", "visualize flow", or "document this".

## Capabilities
1. **Flowcharts**: For logic flows (`graph TD`).
2. **Sequence**: For API calls/Authentication flows (`sequenceDiagram`).
3. **ERD**: For Database schemas (`erDiagram`).

## Rules
- Always use standard Mermaid syntax compatible with GitHub.
- Keep text in nodes concise.
- Use subgraphs for clearer groupings (e.g., `subgraph "Backend"`).
```

---

## 🔍 SEO & Métadonnées

### 3. Skill: `seo-optimizer`
**Status:** **Validé**
**Description:** Garantit que le frontend est optimisé pour le référencement naturel.

```markdown
# Skill: SEO & Accessibility Optimizer
## Context
Triggered when editing `page.tsx`, `layout.tsx`, or `html` files.

## Checklist
1. **Meta Tags**:
   - `title`: Present and < 60 chars?
   - `description`: Present and < 160 chars?
   - `og:image`: Is a social preview defined?
2. **Semantic HTML**:
   - `<h1>`: Only ONE per page?
   - `<img>`: Does it have an `alt` attribute?
   - Links: Do they have descriptive text (not "click here")?
   - Buttons: Do they have `aria-label` if icon-only?

## Action
If any check fails, propose the fix immediately in the code snippet.
```
