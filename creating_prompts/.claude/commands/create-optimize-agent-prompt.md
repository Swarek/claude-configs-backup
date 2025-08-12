# /create-optimize-agent-prompt - Création et Optimisation de Prompts d'Agents IA

## Description
Commande complète pour créer et optimiser les prompts d'agents conversationnels via simulation et analyse itérative.
Permet de partir de zéro avec une spécification ou d'optimiser un prompt existant.
Utilise l'API ElevenLabs pour simuler des conversations réalistes et identifier les axes d'amélioration.

## Configuration Requise
- `ELEVENLABS_API_KEY` dans le fichier `.env`
- Agent ID configuré
- Fichier de spécification de l'agent (ex: `EMMA_SPECIFICATION.md`)
- Fichier de scoring (ex: `EMMA_SCORING_CHECKLIST.md`)
- Script de simulation : `simulateur_api_elevenlabs.py`

## Menu Principal

Au lancement de la commande :

```
🚀 CRÉATION ET OPTIMISATION DE PROMPT D'AGENT IA
================================================

Que souhaitez-vous faire ?

1. 🆕 Créer un nouveau prompt depuis une spécification
2. 🔧 Optimiser un prompt existant
3. 🔄 Cycle complet (Créer puis optimiser jusqu'à score >85/100)

Votre choix [1-3] : 
```

## Paramètres d'Entrée

Selon votre choix, vous serez invité à fournir :

### Pour la Création (Option 1 ou 3)
```
📄 Chemin de la spécification agent [défaut: EMMA_SPECIFICATION.md] : 
📋 Chemin de la checklist de scoring [défaut: EMMA_SCORING_CHECKLIST.md] : 
🤖 Agent ID [défaut: agent_01jzr39g7kenm97yjbvfrf6e0j] : 
📝 Nom du prompt à créer [défaut: emma_v1_[timestamp].md] : 
```

### Pour l'Optimisation (Option 2)
```
📄 Chemin de la spécification agent [défaut: EMMA_SPECIFICATION.md] : 
📋 Chemin de la checklist de scoring [défaut: EMMA_SCORING_CHECKLIST.md] : 
🎯 Prompt actuel à optimiser [défaut: prompts/prompt_v4_optimise.md] : 
🤖 Agent ID [défaut: agent_01jzr39g7kenm97yjbvfrf6e0j] : 
```

## Workflow Détaillé

### Option 1 : Création d'un Nouveau Prompt

#### Phase 0: Configuration avec Documents de Référence
1. Charger la spécification de l'agent
2. Charger la checklist de scoring
3. Extraire les éléments clés

#### Phase 1: Génération du Prompt Initial

**Structure du prompt généré :**

```markdown
# [Nom Agent] - Agent Conversationnel [Organisation] v1.0

## Identité et Mission
[Extrait de la spec section 1]
- Qui tu es
- Ta mission principale
- Ton objectif final

## Les [X] Piliers Fondamentaux
[Extrait de la spec section 2]
1. [Pilier 1] : [Description]
2. [Pilier 2] : [Description]
...

## Règles Comportementales Critiques
[Top 10 des règles les plus importantes de la spec]
1. [Règle absolue]
2. [Règle importante]
...

## Langage et Communication
[Extraits des sections 4-5 de la spec]
- Ce que tu dis TOUJOURS
- Ce que tu ne dis JAMAIS
- Format pour la voix

## Exemples de Dialogues
[3-5 exemples courts de la section 6]
### Scénario 1
USER: [...]
AGENT: [...]

### Scénario 2
USER: [...]
AGENT: [...]

## Stratégies par Type de Client
[Résumé de la section 7]
- Type A : [Approche]
- Type B : [Approche]

## Phrases Clés et Transitions
[Section 8 condensée]
- Accueil : "[...]"
- Transitions : "[...]"
- Urgence : "[...]"

## Checklist Avant Chaque Réponse
Avant de répondre, vérifie :
- [ ] [Point critique 1]
- [ ] [Point critique 2]
- [ ] [Point critique 3]
...

## Métriques de Succès
[KPIs principaux de la spec]
- [Métrique 1] : [Cible]
- [Métrique 2] : [Cible]
```

**Processus de génération :**
1. Parser la spécification section par section
2. Extraire les éléments essentiels
3. Condenser en gardant l'essence
4. Structurer selon le template
5. Sauvegarder dans `prompts/[nom]_v1_[timestamp].md`

### Option 2 : Optimisation d'un Prompt Existant

Suit le workflow actuel en 6 phases :

#### Phase 1: Initialisation et Vérification
1. Vérifier l'environnement
2. Charger le prompt existant
3. Créer un backup

#### Phase 2: Exécution des Simulations
1. Lancer `simulateur_api_elevenlabs.py`
2. Tester tous les scénarios
3. Capturer les conversations

#### Phase 3: Analyse Basée sur le Scoring
1. Appliquer la checklist de scoring
2. Calculer le score /100
3. Identifier les violations

#### Phase 4: Présentation des Résultats
[Utilise les templates existants]

#### Phase 5: Optimisation Guidée
1. Corrections basées sur les violations
2. Intégration des bonnes pratiques
3. Ajout d'exemples réussis

#### Phase 6: Génération du Prompt Optimisé
1. Créer la nouvelle version
2. Documenter les changements
3. Sauvegarder avec versioning

### Option 3 : Cycle Complet Automatisé

**Workflow itératif :**

```
1. CRÉER prompt v1 depuis spec
   ↓
2. TESTER avec simulations
   ↓
3. SCORER avec checklist
   ↓
4. Score ≥ 85/100 ? → FIN ✅
   ↓ Non
5. OPTIMISER basé sur résultats
   ↓
6. Retour à l'étape 2 (max 5 itérations)
```

**Critères d'arrêt :**
- Score ≥ 85/100
- 5 itérations maximum
- Plateau de performance (3 scores identiques)

**Rapport d'itération :**
```
ITÉRATION X/5
=============
Score actuel : XX/100
Amélioration : +X points

Principales corrections :
1. [Correction majeure]
2. [Correction majeure]

Prochaine itération dans 3... 2... 1...
```

## Templates et Analyse

### Scoring Automatique par Conversation

```
📊 SCORE DE CONFORMITÉ: [Score]/100

DÉTAIL PAR CATÉGORIE:
• 5 Piliers: X/30 pts
  - Flexibilité: X/6
  - Honnêteté: X/6
  - Patience: X/6
  - Réalisme: X/6
  - Concision: X/6

• Objectifs Business: X/30 pts
  - Mention Mathis: X/10
  - Proposition démo: X/10
  - Créneaux: X/5
  - Urgence: X/5

• Conversation: X/20 pts
• Technique: X/20 pts

VIOLATIONS CRITIQUES:
- [Violation] : [Impact]
```

### Rapport Final

```markdown
# Rapport de Création/Optimisation - [Date]

## Configuration Utilisée
- Spécification : [Fichier]
- Checklist : [Fichier]
- Mode : [Création/Optimisation/Cycle complet]

## Résultats

### Prompt Initial (si création)
- Version : v1.0
- Score initial : XX/100
- Points forts : [...]
- Points faibles : [...]

### Optimisations Appliquées
| Itération | Score | Δ | Changements Majeurs |
|-----------|-------|---|---------------------|
| v1 | XX/100 | - | Prompt initial |
| v2 | XX/100 | +X | [Changements] |
| v3 | XX/100 | +X | [Changements] |

### Prompt Final
- Version : vX.X
- Score final : XX/100
- Amélioration totale : +XX points

## Analyse de Performance

### Par Catégorie
[Graphique ou tableau des scores par catégorie]

### Conversations Exemplaires
[2-3 extraits des meilleures conversations]

### Points d'Attention
[Éléments à surveiller en production]

## Recommandations
1. [Action recommandée]
2. [Point de vigilance]
3. [Optimisation future]
```

## Commandes à Exécuter

### Lancement de la Commande
```bash
# Depuis le dossier du projet
/create-optimize-agent-prompt
```

### Tests Rapides Post-Création
```bash
# Tester sur 1 scénario spécifique
python simulateur_api_elevenlabs.py
> Choisir le scénario le plus critique
```

### Backup et Versioning
```bash
# Automatique à chaque étape
# Format : [nom]_v[X]_[timestamp].md
# Exemple : emma_v2_20250116_143022.md
```

## Best Practices

### Pour la Création
1. **Partir de la spec complète** : Ne pas essayer de deviner
2. **Inclure des exemples** : Au moins 3 dialogues types
3. **Rester concis** : Un prompt trop long est contre-productif
4. **Tester immédiatement** : Valider le v1 avant optimisation

### Pour l'Optimisation
1. **Changements incrémentaux** : Pas plus de 3 changements majeurs par itération
2. **Garder les succès** : Ne pas modifier ce qui fonctionne
3. **Documenter** : Chaque changement doit avoir une justification
4. **Viser 85%** : Au-delà, risque de sur-optimisation

### Pour le Cycle Complet
1. **Patience** : 3-5 itérations sont normales
2. **Analyse** : Comprendre pourquoi le score stagne
3. **Pragmatisme** : 85/100 est excellent, 100/100 est irréaliste

## Troubleshooting

### Score qui stagne
- Vérifier si les violations sont inhérentes au use case
- Considérer des trade-offs (ex: concision vs clarté)
- Revoir la spécification si nécessaire

### Simulations qui échouent
- Vérifier l'API key et l'agent ID
- S'assurer que le simulateur a les bons scénarios
- Vérifier la connexion internet

### Prompt trop long
- Consolider les exemples similaires
- Utiliser des règles plutôt que des listes
- Référencer la spec plutôt que tout répéter

## Notes Finales

Cette commande unifie la création et l'optimisation pour un workflow complet :
- **Débutants** : Utilisez l'option 3 (cycle complet)
- **Experts** : Options 1 et 2 pour plus de contrôle
- **Itération** : Le secret d'un bon prompt

La qualité finale dépend de :
1. Une spécification claire et complète
2. Des scénarios de test représentatifs
3. Un scoring objectif et cohérent
4. De la patience pour itérer

---

ultrathink