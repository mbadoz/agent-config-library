# 🚧 Zone de Développement (To Do)

Ce fichier liste les Rules et Workflows qui nécessitent plus de travail, de contexte ou d'analyse avant d'être intégrés à la bibliothèque officielle.

## ⚠️ À développer / améliorer

### 1. Rule: Modern Tech Stack
**Feedback:** "Mérite d'être plus détaillé."
**Action requise:**
- Définir les versions exactes (ex: React 19 vs 18).
- Spécifier les librairies préférées pour le State Management (Zustand, Redux Toolkit?), le Fetching (TanStack Query vs useEffect?), le Styling (Tailwind vs CSS Modules?).
- Créer des profils (ex: "Stack Next.js 14" vs "Stack Vite").

### 2. Workflow: `/deep-debug`
**Feedback:** "A utiliser quand l'agent n'a pas réussi du premier coup... Explique son but précis, peut-on l'améliorer ?"
**Propositions d'amélioration:**
- **Mode Recherche**: Ajouter une étape où l'agent va chercher sur GitHub Issues ou StackOverflow (via outil de recherche web) si le bug persiste.
- **Log Parsing**: Ajouter un script pour parser les logs bruts.
- **Dictionomie**: Ajouter une stratégie de "bisect" (commenter la moitié du code pour isoler).

### 3. Workflow: `/security-audit`
**Feedback:** "Mérite d'être développé."
**Propositions d'amélioration:**
- Intégrer des outils spécifiques : `npm audit`, scan de secrets (TruffleHog light?), vérification des headers HTTP de sécurité.
- Générer un score de sécurité.

## ❓ En attente de clarification

### 4. Persona: Saturn (Architect)
**Feedback:** "Faut-il un paramètre ou un workflow ?"
**Question:** Préférez-vous :
- Une commande `/ask-architect` qui switch le mode de pensée "Saturn" temporairement ?
- Un paramètre `--architect` dans le prompt ?
- Un fichier `SATURN.md` séparé que l'on include explicitement ?

### 5. Rule: Test-Mandatory
**Feedback:** "Dans quel contexte tu fais ça ?"
**Explication:** Cette règle est utile en environnement TDD (Test Driven Development) strict. Si vous codez des prototypes rapides, elle est gênante.
**Action:** Créer une variante "Test-Optional" ou "Critical-Path-Only".
