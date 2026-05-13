# financial-services — agents M&A pour Claude Code

Ensemble de subagents Claude Code spécialisés en M&A, inspirés des plateformes d'agents IA déployées récemment par les grandes banques d'investissement (Goldman Sachs, JPMorgan, Morgan Stanley, Citi, BNP Paribas, Bank of America).

## Démarrage rapide

1. Clone le repo et ouvre-le dans Claude Code (CLI, IDE ou web).
2. Lance une session — Claude charge automatiquement les 14 agents définis dans `.claude/agents/`.
3. Décris ta tâche en langage naturel (français ou anglais). Claude route vers le bon spécialiste.

Exemples :

- "Construis-moi un pitchbook sell-side pour une PME industrielle de €80M EBITDA" → `pitchbook-builder`
- "Trouve les acquéreurs potentiels pour un éditeur SaaS B2B européen" → `target-screener`
- "Fais-moi un football field pour Acme Corp" → `valuation-analyst`
- "Modélise la relutivité d'une acquisition cash + actions" → `accretion-dilution-modeler`
- "Liste les filings antitrust nécessaires pour une opération US/EU/UK/Chine" → `antitrust-regulatory-reviewer`
- "Synthétise les notes du meeting avec le CFO de hier" → `client-meeting-debrief`

## Inspiration — agents publiés par les banques

| Banque | Plateforme / Agent | Capacité reproduite |
|---|---|---|
| Goldman Sachs | GS AI Assistant + Devin (Cognition) | Memos sectoriels, screening, compliance monitoring |
| JPMorgan | LLM Suite | Génération de decks, comps, agents de workflow |
| Morgan Stanley | AI @ Morgan Stanley Debrief + Assistant + super agents | Notes de meeting, recherche interne |
| Citi | Arc | Préparation de meeting client, synthèse, exécution |
| BNP Paribas | IB Portal | Assemblage de pitch à partir de matériaux existants |
| Bank of America | Briefing agents | Briefs clients prêts à l'emploi |

## Structure

```
.claude/
  agents/
    pitchbook-builder.md
    target-screener.md
    valuation-analyst.md
    trading-comps-analyst.md
    precedent-transactions-analyst.md
    lbo-modeler.md
    accretion-dilution-modeler.md
    synergy-analyst.md
    cim-drafter.md
    due-diligence-lead.md
    sector-research-analyst.md
    client-meeting-debrief.md
    antitrust-regulatory-reviewer.md
    compliance-conflicts-reviewer.md
CLAUDE.md
README.md
```

Voir `CLAUDE.md` pour le catalogue détaillé, les conventions et l'orchestration multi-agents sur un deal complet.

## Avertissement

Les agents `antitrust-regulatory-reviewer` et `compliance-conflicts-reviewer` produisent des pré-analyses banker, **pas** des avis juridiques. Toute sortie doit être validée par les conseils juridiques compétents et les fonctions de contrôle de la firme avant usage externe. Aucun agent n'invente de chiffres — chaque donnée quantitative doit citer sa source.
