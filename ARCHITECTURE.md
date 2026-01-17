# ARCHITECTURE.md - Architecture Conceptuelle du Projet AutoResearch Agent

## 0.6 — Architecture conceptuelle

Le système repose sur une architecture multi-agents figée avec 4 agents spécialisés :

| Agent | Rôle |
|-------|------|
| PlannerAgent | Analyse la requête et crée un plan |
| ResearchAgent | Exécute le plan via MCPs |
| SynthesisAgent | Organise et rédige |
| CriticAgent | Vérifie cohérence et sources |

⚠️ Aucun agent supplémentaire ne sera ajouté sans justification écrite préalable.

## 0.7 — MCPs initiaux

Les MCPs (Model Context Protocols) définissent les contrats d'interaction avec les outils externes :

| MCP | Responsabilité |
|-----|---------------|
| arXivMCP | Recherche d'articles |
| PDFMCP | Extraction structurée |
| GitHubMCP | Analyse de repos liés |
| PythonMCP | Calculs / tableaux |

Ces MCPs sont définis par contrat uniquement, sans implémentation initiale.