# Politique de Branches

Pour notre projet, nous avons adopté la méthodologie GitHub Flow pour la gestion des branches. Cette approche simple et efficace favorise la collaboration et assure une intégration continue des modifications. Voici les éléments clés de cette méthode :

## Branche Principale (Main)
- **Branche Main** : La branche `main` contient toujours le code en production. Elle est stable et prête à être déployée à tout moment.

## Branches de Fonctionnalités (Feature Branches)
- **Branches de Fonctionnalités** : Chaque nouvelle fonctionnalité ou correctif est développé dans une branche distincte créée à partir de `main`. Le nom de la branche doit refléter clairement son contenu. Actuellement, nous nommons les branches en fonction du numéro du laboratoire en cours.

## Commits Fréquents
- **Commits Fréquents** : Les modifications doivent être commit fréquemment et poussées vers la branche de développement, permettant ainsi de suivre l'évolution du travail et de détecter rapidement les problèmes.

## Pull Requests
- **Pull Requests** : Une fois le développement terminé, une Pull Request (PR) est ouverte pour fusionner la branche de fonctionnalité dans `main`.

## Fusion
- **Fusion** : Le code fusionné dans `main` est automatiquement déployé en production si toutes les vérifications sont positives, garantissant ainsi une livraison continue et rapide des nouvelles fonctionnalités et des correctifs sans compromettre le code existant.