# 📊 Analyse des Meilleures Pratiques (Reddit vs Generic)

Suite à l'analyse de vos retours ("Bien", "Très Bien" sur les sources Reddit vs "A développer/bof" sur les autres), voici ce qui définit un **bon composant agentique** selon votre profil.

## 1. Ce qui marche (The "Reddit Factor")
Vos préférences s'alignent avec les utilisateurs avancés ("Power Users") :

*   **Honest & Raw (Brut & Honnête)** : Vous préférez un agent qui se critique lui-même (`Adversarial Reviewer`) plutôt qu'un agent "Yes-Man" poli.
*   **Fail-Safe (Sécurité d'échec)** : Vous avez validé l'**Impasse Detector**. Un bon workflow ANTICIPE l'échec. Il ne suppose pas que tout va marcher. Il a un plan B (stop, report).
*   **Actionable Visuals (Visuel Actionnable)** : `Mermaid Diagram` et `/verify-ui` sont des succès. Pourquoi ? Parce qu'ils transforment du code abstrait en quelque chose que vous pouvez juger instantanément (une image).
*   **Automation of Drudgery (Automatisation de la corvée)** : `/pr-ready`. Vous aimez quand l'agent fait le sale boulot (lint, test, résumé, git status) en une seule commande.

## 2. Ce qui ne marche pas (The "Generic Factor")
*   **Vague Instructions** : "Modern Tech Stack" était trop flou. Une bonne règle doit être **spécifique** (versions, libs exactes), sinon elle ne sert à rien.
*   **Obvious Behaviour** : "Plan-First" a été rejeté car "l'agent le fait déjà". Une règle ne doit pas réinventer la roue, elle doit modifier le comportement par défaut (ex: le rendre plus "curt" avec No-Yapping, ou plus "sécurisé").
*   **Context-less Rules** : "Test-Mandatory" sans contexte est rejetée. Une règle doit savoir "quand" s'appliquer.

## 3. Conclusion pour la suite
Pour les prochains workflows/rules, je viserai toujours :
1.  **La Spécificité Technique** (Pas de blabla, des commandes précises).
2.  **L'Autocritique** (L'agent doit douter de lui-même pour être fiable).
3.  **Le Rendu Visuel** (Diagrammes, screenshots).
4.  **La Gestion d'Erreur Explicite** (Que faire quand ça plante ?).
