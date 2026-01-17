# SCOPE.md - Périmètre Fonctionnel du Projet AutoResearch Agent

## 0.1 — Problème à résoudre

Lire, comparer et synthétiser plusieurs articles scientifiques ou techniques est lent, coûteux et difficile à faire de manière fiable, car les informations sont dispersées, non structurées et nécessitent une vérification croisée.

Le système vise à :
- Réduire le temps d'analyse
- Améliorer la traçabilité des sources
- Éviter les hallucinations

## 0.2 — Objectif du système

Construire un agent autonome capable de planifier une recherche technique, d'utiliser des outils spécialisés via MCPs, et de produire un rapport structuré, sourcé et vérifiable, sous contrainte stricte de budget d'appels API.

## 0.3 — Cas d'usage cibles

**Utilisateurs cibles :**
- Étudiants M2 / ingénieurs IA
- Doctorants / chercheurs
- Ingénieurs ML en R&D

**Exemples de requêtes :**
- "Comparer SAC, PPO et TD3 en termes de stabilité et sample efficiency"
- "Quels sont les derniers travaux sur RAG multi-agents ?"

## 0.4 — Scope fonctionnel

✅ Le système DOIT :
- Décomposer une question complexe
- Décider quels outils utiliser
- Rechercher des articles scientifiques
- Lire et structurer le contenu des PDFs
- Comparer plusieurs approches
- Générer un rapport structuré
- Citer explicitement ses sources
- Respecter des limites d'appels API

## 0.5 — Hors-scope explicite

❌ Le système NE DOIT PAS :
- Naviguer sur le web généraliste
- Répondre sans sources
- Générer du code ML complet
- Appeler une API sans justification
- Optimiser pour la vitesse temps réel
- Être un chatbot conversationnel