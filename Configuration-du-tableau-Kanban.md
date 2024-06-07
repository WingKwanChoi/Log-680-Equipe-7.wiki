## Configuration du tableau Kanban

Dans le cadre du projet Kanban, nous avons choisi de prendre cinq colonnes pour représenter les étapes du processus de développement.

1. **Ajouter des colonnes** :
   - **Backlog** : Tâches à effectuer, non planifiées pour un travail immédiat.
   - **À faire** : Tâches priorisées et planifiées pour un futur proche.
   - **En cours** : Tâches actuellement en cours de réalisation.
   - **Revue** : Tâches terminées en attente d'examen.
   - **Terminée** : Tâches examinées et complétées.

---

2. **Définir des automatisations** : Nous avons mis en place des déclencheurs (workflows) automatisés pour améliorer l'efficacité et la gestion des tâches. Lorsqu'une nouvelle tâche est créée, un déclencheur automatique l'ajoute directement à la colonne "Backlog", garantissant que toutes les nouvelles tâches sont capturées et prêtes à être priorisées. De même, lorsqu'une tâche est terminée, un autre déclencheur déplace automatiquement cette tâche dans la colonne "Terminée". Ces workflows permettent une gestion plus fluide et plus structurée des tâche.