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

---

## 🧠 Apprentissage Continu

### 4. Skill: [`adaptive-learner`](./adaptive-learner/)
**Status:** **Validé (Coup de cœur)**
**Description:** Méta-skill qui permet à l'IA de **s'améliorer en continu** sur n'importe quel domaine, en apprenant de vos feedbacks.

---

### 🤔 C'est quoi ce skill ?

Imaginez : vous demandez à l'IA de créer une vidéo publicitaire (VSL). Le résultat est moyen. Vous lui montrez une bonne vidéo et une mauvaise, et vous lui expliquez ce qui marche.

**Sans ce skill**, l'IA va retenir des choses inutiles :
- ❌ *"La bonne vidéo utilise du rouge"* (le rouge dépend du produit !)
- ❌ *"Elle montre un avion"* (rien à voir avec le succès !)

**Avec ce skill**, l'IA comprend les **vrais principes** :
- ✅ *"Aucun plan ne reste statique plus de 2 secondes"*
- ✅ *"Les images ne dépassent jamais 40% de l'écran"*
- ✅ *"Le hook d'ouverture doit accrocher en moins de 3 secondes"*

En plus, chaque principe est traduit **en code concret** pour que l'IA sache exactement comment l'appliquer.

---

### 🔧 Comment ça marche ? (en simple)

Le skill fonctionne en **3 phases** :

```
📋 PHASE 1 : DÉCOUVERTE
   L'IA vous pose des questions pour comprendre votre domaine
   → Elle crée un "profil d'apprentissage" dédié

🔬 PHASE 2 : APPRENTISSAGE
   Vous donnez du feedback (bon/mauvais exemples + commentaires)
   → L'IA filtre les observations pour ne garder que les
     principes universels et transférables
   → Elle les stocke avec leur traduction en code

🚀 PHASE 3 : APPLICATION
   L'IA consulte ses principes appris avant chaque production
   → Le résultat s'améliore à chaque itération !
```

#### Le filtre intelligent (le cœur du skill)

Chaque observation passe par **3 questions filtres** :

| # | Question | Si OUI | Si NON |
|---|----------|--------|--------|
| 1 | *"Ça changerait si le produit changeait ?"* | ❌ Rejeté (c'est contextuel) | ✅ Continue |
| 2 | *"On peut le dire sans citer un contenu précis ?"* | ✅ Continue | ❌ Rejeté (trop spécifique) |
| 3 | *"C'est une question de COMMENT plutôt que de QUOI ?"* | ✅ **Principe validé !** | ❌ Rejeté |

---

### 📖 Comment l'utiliser ?

#### Étape 1 : Créer un profil d'apprentissage

Dites simplement à l'agent :

> *"Crée un profil d'apprentissage pour [votre domaine]"*

Exemples :
- *"Crée un profil d'apprentissage pour la création de VSL"*
- *"Crée un profil d'apprentissage pour le coaching commercial"*
- *"Crée un profil d'apprentissage pour la curation de contenu"*

L'agent va vous poser des questions pour bien comprendre :
1. **Votre domaine** → Quel sujet ? Quelle audience ?
2. **Votre livrable** → Qu'est-ce qu'il produit ? Avec quels outils ?
3. **Le succès** → Comment vous jugez si c'est bon ou mauvais ?
4. **Les catégories** → Quels aspects analyser en priorité ?

#### Étape 2 : Donner du feedback

Après chaque production, donnez votre avis :

> *"Voici deux exemples : celui-ci est bon (score 8/10), celui-là est mauvais (score 3/10). Dans le bon, le rythme est rapide et les plans changent souvent. Dans le mauvais, les images restent figées trop longtemps."*

L'agent va :
1. Analyser vos observations
2. Filtrer le contextuel du structurel
3. Formuler des principes (concept + code)
4. Les stocker pour les appliquer la prochaine fois

#### Étape 3 : Profiter de l'amélioration !

À chaque nouvelle production, l'agent consulte automatiquement les principes qu'il a appris. Plus vous donnez de feedback, meilleur il devient. 📈

---

### 💡 Exemples d'utilisation par domaine

| Domaine | Ce que l'IA apprend | Exemple de principe |
|---------|---------------------|---------------------|
| **VSL / Vidéo** | Rythme, composition, effets | *"Un plan ne reste pas statique > 2 sec"* |
| **Recherche / Curation** | Pertinence, format de présentation | *"Toujours inclure le lien source + un résumé en 2 lignes"* |
| **Vente / Commercial** | Techniques d'ouverture, objections | *"Poser une question ouverte dans les 30 premières secondes"* |
| **Code / Review** | Architecture, patterns | *"Séparer la logique métier des contrôleurs"* |
| **Design / UI** | Hiérarchie, espacement | *"Le CTA principal doit avoir un contraste ratio > 4.5:1"* |
