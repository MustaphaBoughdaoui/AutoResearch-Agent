# CONSTRAINTS.md - Contraintes d'Ingénierie du Projet AutoResearch Agent

## 0.8 — Contraintes d'ingénierie (non négociables)

- **Cache-first** : Prioriser l'utilisation du cache avant tout appel externe
- **Rate-limit aware** : Respecter strictement les limites d'appels API
- **Logs explicites** : Journalisation détaillée de toutes les actions
- **Code écrit manuellement** : Pas d'utilisation d'IA pour générer du code
- **Pas de magie LangChain** : Utilisation explicite et contrôlée des fonctionnalités

Ces contraintes sont considérées comme des fonctionnalités, pas des limitations.

## 0.9 — Critères de succès (mesurables)

Le projet est considéré comme réussi si :

- Un rapport contient ≥ 3 sources vérifiées
- Aucun appel API inutile n'est effectué
- Le pipeline est entièrement reproductible
- Chaque fichier du code peut être expliqué de manière détaillée