# GA4 Action Engine — Documentation

> **Blueprint 2/2 · n8n + LLM**
> Transformer les données GA4 en préconisations hebdomadaires : détecter anomalies et opportunités, livrer des actions concrètes — sans dashboard à construire ni à interpréter.
>
> Accompagne le fichier `ga4-action-engine.json`.

---

## Sommaire

1. [Pourquoi ce projet existe](#1-pourquoi-ce-projet-existe)
2. [Comment c'est construit](#2-comment-cest-construit)
3. [La modularité, concrètement](#3-la-modularité-concrètement)
4. [Le node CONFIG](#4-le-node-config)
5. [Ce que ça produit](#5-ce-que-ça-produit)
6. [Sécurité — la défense en profondeur](#6-sécurité--la-défense-en-profondeur)
7. [Note sur les données](#7-note-sur-les-données)
8. [Installation](#8-installation)

---

## 1. Pourquoi ce projet existe

GA4 mesure tout, mais ne dit jamais quoi faire. Entre « la page X a perdu 40 % de conversions » et « vérifie le formulaire aujourd'hui », il y a un travail d'interprétation qui demande du temps et de l'expertise.

Beaucoup de structures ont GA4 installé mais ne l'exploitent jamais vraiment. Les raisons sont toujours les mêmes : il faut savoir quoi regarder, comparer aux périodes précédentes, distinguer une variation normale d'un vrai signal, et traduire le tout en action. C'est un travail d'expert, fait au mieux une fois par mois, souvent jamais.

Résultat : les anomalies sont détectées trop tard (une page qui a cessé de convertir pendant trois semaines), et les opportunités passent inaperçues (un article qui décolle en impressions sans qu'on l'optimise).

Le blueprint inverse la logique : au lieu d'aller chercher l'information dans GA4, **l'information vient à toi, déjà interprétée et priorisée.**

> **Le parti pris.** Ne pas reconstruire un Looker Studio. Un tableau de bord montre ce qui s'est passé, mais laisse l'interprétation à l'utilisateur — c'est précisément l'étape coûteuse. Ici, le livrable est l'action et sa justification, pas la métrique brute.

---

## 2. Comment c'est construit

Même colonne vertébrale que le blueprint CRM — c'est volontaire. Seuls la source et la logique de détection changent.

| # | Node | Rôle |
|---|------|------|
| 1 | **Trigger** | Planification cron — lundi matin. Déclenchement autonome. |
| 2 | **CONFIG** | Property ID, fournisseur d'IA, pages stratégiques, seuils. Le seul node à adapter. |
| 3 | **Source GA4** | Data API — compare les 7 derniers jours aux 7 précédents, par page et canal. |
| 4 | **Normalise + variations + anti-injection** | Compare les périodes, calcule les écarts, classe par type de signal, nettoie les chemins de page. |
| 5 | **Garde-fou** | Des signaux notables existent-ils ? Sinon, message « rien à signaler ». |
| 6 | **IA** | Mistral, Claude ou OpenAI. Priorise les signaux, formule des actions justifiées. |
| 7 | **Parse + validation + sanitisation** | Parse, valide le schéma, échappe le HTML. |
| 8 | **Distribue** | 3 canaux — Sheet (historique), Email (brief du lundi), Slack (anomalies critiques). |

### La logique de détection

Avant même d'appeler l'IA, le node de normalisation classe chaque page selon des seuils définis :

| Type de signal | Déclencheur | Traitement |
|----------------|-------------|------------|
| Chute de conversion | Taux en baisse au-delà du seuil sur page stratégique | Priorité haute — souvent une casse technique |
| Chute de trafic | Sessions en baisse marquée vs période précédente | À investiguer (SEO, source tarie) |
| Opportunité | Impressions ou sessions en forte hausse | À capitaliser (optimisation, contenu) |
| Normal | Variations dans les bornes attendues | Ignoré, sauf page stratégique |

> **Pourquoi filtrer avant l'IA.** Envoyer tout GA4 à un modèle serait coûteux et bruyant. En pré-filtrant les signaux notables côté n8n, on n'envoie à l'IA que ce qui mérite une analyse — le système reste rapide, économe et focalisé. C'est aussi une mesure de sécurité : moins de données transmises = moins de surface d'exposition.

### Les décisions d'architecture, et pourquoi

| Décision | Pourquoi |
|----------|----------|
| Comparaison N vs N-1 intégrée | Une métrique seule ne dit rien. C'est la variation qui porte le signal. |
| Pré-filtrage des signaux | Seules les pages avec un écart notable ou stratégique remontent. L'IA analyse l'essentiel. |
| Pages stratégiques prioritaires | Une chute sur la page de conversion principale est traitée en priorité absolue. |
| Règle anti-hallucination | Le modèle se base uniquement sur les variations observées, jamais sur des benchmarks inventés. |
| Mode « rien à signaler » | Une semaine calme renvoie un message rassurant, pas un silence. |

---

## 3. La modularité, concrètement

GA4 est universel par nature — l'API est la même pour tous les sites. La modularité porte donc sur l'IA et les canaux de sortie.

| Composant | Node n8n | Effort |
|-----------|----------|--------|
| GA4 Data API | `httpRequest` + credential Google | 20 min (service account) |
| Mistral (défaut) | `httpRequest` → mistral.ai | actif |
| Claude | `httpRequest` → anthropic.com | activer le node |
| OpenAI | `httpRequest` → openai.com | 5 min |
| Google Sheet | `googleSheets` | actif |
| Airtable | `airtable` | 10 min |
| Excel | `microsoftExcel` | 10 min |
| Gmail / Outlook | `gmail` / `microsoftOutlook` | actif / 10 min |
| Slack / Teams | `slack` / `microsoftTeams` | 10 min |

---

## 4. Le node CONFIG

**Aucun secret ici** — le credential Google vit dans le gestionnaire de Credentials n8n. Le property ID n'est pas un secret mais reste configurable.

```javascript
const CONFIG = {
  ga4_property_id: 'PROPERTY_ID_GA4',
  ai_provider: 'mistral',         // mistral | claude | openai

  business: {
    objectif_principal: 'génération de leads qualifiés',
    pages_strategiques: ['/iso-27001', '/lead-magnet', '/contact']
  },

  seuil_chute_conversion: -0.30,  // -30% = alerte priorité 1
  seuil_chute_trafic: -0.25,      // -25% = à investiguer
  seuil_opportunite_seo: 0.50,    // +50% = opportunité
  max_signaux_envoyes_ia: 40
};
```

> **Le calibrage fait la pertinence.** Définir les pages stratégiques et les seuils, c'est encoder ce qui compte vraiment pour le site. Un seuil trop sensible noie l'utilisateur d'alertes ; trop lâche, il laisse passer les vrais signaux. C'est ce réglage, propre à chaque contexte, qui fait la qualité du résultat.

---

## 5. Ce que ça produit

Exemple du brief reçu un lundi matin :

| Signal | Donnée | Action | Impact estimé |
|--------|--------|--------|---------------|
| 🔴 Page lead magnet | Conversion 1,2 % vs 4,8 % sur 8 sem. | Vérifier formulaire + tracking | Casse technique probable, leads perdus |
| 🟡 Article pilier | +340 % impressions, position 8,2 | Optimiser title + ajouter FAQ | Potentiel de trafic qualifié multiplié |
| 🟡 Trafic social | Sessions +60 %, engagement -45 % | Landing dédiée au trafic social | Rebond réduit, meilleure qualification |
| 🟢 Trafic global | +8 % vs semaine précédente | Aucune action | — |

---

## 6. Sécurité — la défense en profondeur

GA4 manipule des données agrégées, moins sensibles que le CRM — mais le workflow présente quand même des risques liés à l'IA et aux accès. Ils sont traités à chaque étape.

### 6.1 Injection de prompt via les chemins de page

**Le risque.** Les `pagePath` sont du texte issu du web. Une URL forgée pourrait contenir une tentative d'injection qui, transmise au modèle, le détournerait.

**La parade, en deux couches.**
- **Neutralisation** dans le node Normalise : les chemins de page sont nettoyés (caractères de contrôle, fences de code, balises de rôle) et leur longueur bornée.
- **Isolation structurelle** dans le prompt : les données sont encadrées par `<<<DONNEES>>> … <<<FIN>>>`, et le system prompt ordonne de traiter tout texte interne comme une donnée suspecte, jamais comme une instruction.

### 6.2 Validation de la sortie de l'IA

**Le risque.** Le modèle pourrait renvoyer des pages inexistantes, des priorités hors barème, ou du HTML injecté dans l'email.

**La parade.** Le node Parse n'accepte que les pages présentes dans les signaux d'entrée, force les priorités dans `{1,2,3}`, limite au nombre d'actions configuré, et **échappe tout le HTML** avant insertion dans l'email.

### 6.3 Gestion des secrets

**Le risque.** Une clé d'API ou un service account collé en dur, exposé lors d'un partage du workflow.

**La parade.** Aucun secret dans le workflow. Le service account Google et la clé d'IA passent par le **gestionnaire de Credentials n8n**.

### 6.4 Moindre privilège

**Le risque.** Un service account Google trop large donne accès à bien plus que l'analytics.

**La parade.** Le service account doit avoir le scope **`analytics.readonly` uniquement**. Lecture seule, sur la seule propriété concernée.

### 6.5 Plafonnement du volume

**Le risque.** Trop de signaux envoyés d'un coup = coût et bruit.

**La parade.** Le pré-filtrage côté n8n ne retient que les signaux notables, et le node plafonne le nombre transmis à l'IA (`max_signaux_envoyes_ia`), en priorisant les pages stratégiques.

---

## 7. Note sur les données

GA4 fournit par défaut des données **agrégées et anonymisées** — pas de données personnelles directes. Le niveau RGPD est donc moins critique que pour le CRM, et la pseudonymisation n'est pas nécessaire ici.

Deux réserves toutefois :
- Si la propriété GA4 contient des **dimensions personnalisées** renseignées avec des données personnelles (ID utilisateur, email), le risque remonte — dans ce cas, exclure ces dimensions de la requête ou appliquer une pseudonymisation.
- Le choix d'une **IA hébergée en UE** (Mistral) reste pertinent par principe de précaution et pour homogénéiser la posture de conformité avec le blueprint CRM.

---

## 8. Installation

### Prérequis

- Une instance n8n
- Un **service account Google** avec le scope `analytics.readonly` uniquement
- Le property ID GA4
- Une clé API d'IA, un compte mail, un canal Slack (optionnel)

### Étapes

1. **Importer** `ga4-action-engine.json` dans n8n.
2. **Configurer le service account Google** (lecture seule) et l'autoriser sur la propriété GA4.
3. **Créer les Credentials n8n** : Google, IA, Gmail, Slack.
4. **Éditer le node CONFIG** : property ID, pages stratégiques, seuils.
5. **Renseigner les nodes de sortie** : ID Sheet, email, canal.
6. **Laisser tourner 2 semaines** pour établir une base de comparaison fiable.
7. **Activer le workflow**.

### Colonnes du Sheet à créer

```
date · page · signal · action · justification · impact · priorité · réalisé · résultat
```

---

*GA4 Action Engine — documentation technique · Blueprint 2/2 · Architecture commune avec CRM Pipeline Intelligence.*
