# CLAUDE.md — financial-services

This repository ships a team of M&A subagents that Claude Code auto-routes based on the task. The agents replicate the workflows that Goldman Sachs (GS AI Assistant, Devin), JPMorgan (LLM Suite), Morgan Stanley (AI @ MS Debrief, super agents), Citi (Arc), BNP Paribas (IB Portal), and Bank of America (briefing agents) have rolled out to their bankers in 2025-2026.

## How to use

Just describe the M&A task in plain language. Claude reads `.claude/agents/*.md` at session start and routes to the right specialist. You can also invoke one explicitly: "use the valuation-analyst agent to build a football field for Acme".

For larger deals, chain agents — typical sell-side flow:

1. `sector-research-analyst` → market & M&A context
2. `target-screener` → buyer universe
3. `valuation-analyst` (with `trading-comps-analyst`, `precedent-transactions-analyst`, `lbo-modeler`) → football field
4. `pitchbook-builder` → assemble the deck
5. `compliance-conflicts-reviewer` → before any external send
6. `cim-drafter` → process materials once mandated
7. `due-diligence-lead` → during the process
8. `antitrust-regulatory-reviewer` → before signing
9. `accretion-dilution-modeler` + `synergy-analyst` → strategic-buyer pitches
10. `client-meeting-debrief` → after every client interaction

## Agent catalog

| Agent | Inspired by | When to use |
|---|---|---|
| `pitchbook-builder` | JPMorgan LLM Suite, BNP Paribas IB Portal | Drafting pitches, MPs, IC memos |
| `target-screener` | GS AI Assistant, Citi Arc | Buyer / target universes |
| `valuation-analyst` | GS AI platform | Full football-field valuations |
| `trading-comps-analyst` | JPM LLM Suite | Public peer multiples |
| `precedent-transactions-analyst` | JPM LLM Suite | Historical deal multiples |
| `lbo-modeler` | GS hybrid workforce | Sponsor IRR / debt capacity |
| `accretion-dilution-modeler` | GS AI platform | Merger EPS impact |
| `synergy-analyst` | BofA briefing agents | Sizing cost & revenue synergies |
| `cim-drafter` | JPM LLM Suite, BNP IB Portal | Teaser / CIM / process letters |
| `due-diligence-lead` | Citi Arc | DD checklist & red-flag review |
| `sector-research-analyst` | GS AI Assistant | Sector primers & thematic memos |
| `client-meeting-debrief` | Morgan Stanley AI @ MS Debrief | Post-meeting notes & follow-ups |
| `antitrust-regulatory-reviewer` | GS risk-compliance layer | Merger control & FDI screening |
| `compliance-conflicts-reviewer` | GS risk-compliance layer | New-business intake |

## Conventions

- **No invented numbers.** Every quantitative claim must carry a source. Agents are instructed to flag data gaps as `[Data still required: ...]`.
- **English working language** for agent outputs (M&A vocabulary is standardized). The user may continue conversing in French.
- **Heavy reasoning agents** (`valuation-analyst`, `lbo-modeler`, `accretion-dilution-modeler`, `antitrust-regulatory-reviewer`) run on Opus. Drafting / synthesis agents run on Sonnet.
- **Legal disclaimers**: `antitrust-regulatory-reviewer` and `compliance-conflicts-reviewer` are bankers' pre-screens, not legal opinions. Outputs must be validated by qualified counsel and the firm's control functions before any external use.

## Adding a new agent

Drop a markdown file in `.claude/agents/` with the standard frontmatter (`name`, `description`, `tools`, `model`). Keep the `description` specific so Claude routes correctly — vague descriptions create routing collisions. See existing files for the structure (Mission / Workflow / Output format / Red flags).
