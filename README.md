# GA4 Action Engine

> Blueprint n8n + LLM. Chaque lundi, les données GA4 deviennent des préconisations concrètes et priorisées — sans dashboard à construire ni à interpréter.

Transforme une propriété GA4 en brief hebdomadaire d'actions : quelle page corriger, quelle opportunité capitaliser, pourquoi. Détecte anomalies et opportunités, et livre l'action — pas la métrique brute.

## Ce que ça fait

- Interroge la GA4 Data API (lecture seule), compare 7 derniers jours vs 7 précédents
- Classe chaque page par type de signal (chute conversion, chute trafic, opportunité)
- Fait analyser et prioriser par un LLM (max 5 actions justifiées)
- Distribue sur 3 canaux : **Google Sheet** (historique), **Email** (brief du lundi), **Slack** (anomalies)

## Architecture

```
Trigger (cron lundi 7h) → CONFIG → Source GA4 → Normalise + variations + anti-injection
  → Garde-fou → Prompt isolé → IA → Parse + validation → Formatage → 3 sorties
```

Même colonne vertébrale que le blueprint CRM — volontairement. Seules la source et la logique de détection changent.

## Modularité

| Composant | Options |
|-----------|---------|
| Source | GA4 Data API (universel) |
| IA | Mistral (défaut, EU) · Claude · OpenAI |
| Dashboard | Google Sheet · Airtable · Excel |
| Canaux | Gmail/Outlook · Slack/Teams |

## Installation

1. Importer `ga4-action-engine.json` dans n8n (*Import from File*)
2. Créer un **service account Google** avec le scope `analytics.readonly` **uniquement**
3. Créer les **Credentials** n8n : Google, IA, Gmail, Slack — **jamais de clé en dur**
4. Éditer le node **CONFIG** : property ID, pages stratégiques, seuils
5. Laisser tourner 2 semaines pour établir une base de comparaison, puis activer

Documentation complète : [`doc-ga4-action-engine.md`](./doc-ga4-action-engine.md)

## Sécurité

- **Anti-injection de prompt** — les chemins de page (texte issu du web) sont nettoyés puis isolés dans un bloc délimité
- **Validation de sortie** — seules les pages réelles sont acceptées, HTML échappé, priorités bornées
- **Pré-filtrage** — seuls les signaux notables sont envoyés à l'IA (moins de surface d'exposition, moins de coût)
- **Secrets** — jamais dans le workflow, uniquement dans les Credentials n8n
- **Moindre privilège** — service account Google en lecture seule

> ⚠️ **Avant de committer un export n8n** : ne jamais pousser un JSON qui contiendrait des credentials. Le `.gitignore` fourni exclut les exports locaux par précaution.

## Note sur les données

GA4 fournit des données agrégées et anonymisées — le risque RGPD est plus faible que pour le CRM. Deux réserves : exclure les dimensions personnalisées contenant des données personnelles, et préférer une IA hébergée en UE par précaution.

## Avertissement

Blueprint fourni comme preuve de concept et base de travail. Quiconque le déploie sur des données réelles doit mener ses propres tests et valider sa conformité selon son contexte.

## Licence

MIT (ou la licence de ton choix — à ajouter).
