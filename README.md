# GAIN-kit — Assistant IA pour la documentation des projets IA

## 1. Description du projet

Le projet **GAIN-kit** vise à simplifier, accélérer et améliorer la rédaction de la GAIN (*Global Analytics Implementation Note*), le document technique qui accompagne un projet d’intelligence artificielle avant sa mise en production.

Aujourd’hui, cette documentation peut représenter plusieurs dizaines de pages et nécessite un travail important de rédaction, de justification méthodologique et de vérification des exigences.

L’idée est de proposer un **assistant IA conversationnel capable d’accompagner le data scientist tout au long de la rédaction**, en lui posant les bonnes questions, en identifiant les informations manquantes, en challengeant ses choix méthodologiques et en rédigeant directement les sections du document.

L’utilisateur conserve la maîtrise du contenu et des décisions scientifiques.

## 2. Expérience utilisateur

L’application reprend le principe d’Overleaf, avec une interface divisée en deux parties.

| Partie gauche — Conversation | Partie droite — Documentation |
|---|---|
| Discussion avec l’agent IA | Aperçu de la GAIN en temps réel |
| Questions et clarifications | Actualisation automatique |
| Suggestions méthodologiques | Mise en évidence des modifications |
| Validation des propositions | Consultation des versions précédentes |

L’utilisateur peut commencer une nouvelle GAIN ou reprendre un document existant. Il peut également discuter en français pendant que l’agent rédige la documentation en anglais. 

## 3. Architecture technique globale

```mermaid
flowchart TB
    U["Data Scientist"] <--> F
    G["GitLab<br>Code et Skills"] --> D

    subgraph D["Application Domino"]
        F["Frontend Streamlit<br>Chat et aperçu GAIN"]
        B["Backend OpenCode<br>Agent et orchestration"]
        F <-->|API HTTP| B
    end

    F <-->|Authentification et droits| A["API Domino"]
    B <-->|Inférence| L["LLM interne<br>Infrastructure GPU"]
    B <-->|Lecture et écriture| S["Datasets Domino<br>GAIN et sessions"]
    B -->|Traces techniques| P["Phoenix"]
```

L’architecture proposée repose sur une application centralisée dans Domino, accessible à plusieurs utilisateurs, avec une séparation de leurs documents et de leurs conversations. 

### Les principales briques techniques

| Composant | Rôle |
|---|---|
| **Domino** | Héberger l’application et gérer les accès aux ressources. |
| **Streamlit** | Construire l’interface web avec le chat et l’aperçu du document. |
| **OpenCode** | Exécuter l’agent IA et gérer ses interactions avec les outils. |
| **API HTTP** | Permettre la communication entre le frontend et le backend. |
| **API Domino** | Identifier l’utilisateur et retrouver ses ressources autorisées. |
| **LLM** | Comprendre les demandes, analyser les informations et générer du texte. |
| **GPU** | Fournir la puissance de calcul nécessaire à l’exécution du LLM. |
| **Datasets Domino** | Conserver les documents et les informations nécessaires à la reprise du travail. |
| **GitLab** | Centraliser le code de l’application et les instructions de l’agent. |
| **Git** | Conserver l’historique des modifications de chaque GAIN. |
| **Phoenix** | Observer le comportement et les performances de l’agent. |

## 4. Le fonctionnement de l’agent IA

L’agent constitue le cœur fonctionnel de l’application. Il possède une autonomie de niveau 3, ce qui signifie qu’il peut déterminer lui-même les prochaines actions pertinentes en fonction de la conversation et de l’état du document.

### Le LLM

Le LLM est le modèle de langage utilisé par l’agent pour comprendre, raisonner et rédiger.

Il pourrait être hébergé sur les GPU internes de l’entreprise et mutualisé entre plusieurs utilisateurs ou agents.

### Le Harness

Le *harness* désigne l’ensemble des mécanismes qui permettent au LLM de fonctionner comme un agent.

Il regroupe notamment :

- Les instructions générales et les règles de comportement.
- La gestion du contexte et de la mémoire.
- Les outils disponibles.
- Les permissions et restrictions.
- La gestion des sessions.
- Les mécanismes de validation humaine.

**OpenCode jouerait ce rôle de harness** dans l’architecture envisagée.

### Les Skills

Les *skills* représentent les connaissances et instructions spécialisées dont l’agent dispose pour accomplir une tâche.

Chaque section de la GAIN pourrait disposer de son propre fichier `SKILL.md`.

| Skill | Responsabilité |
|---|---|
| Standard 1.1 | Comprendre et formaliser le besoin métier. |
| Standard 2.2 | Vérifier la description des données. |
| Standard 2.5 | Examiner la stratégie d’évaluation. |
| Standard 2.6 | Vérifier le choix et la justification des métriques. |
| Standard 3.5 | Identifier les risques de fuite de données. |
| Standard 4.3 | Documenter le monitoring et le réentraînement. |
| Standard 4.4 | Documenter l’architecture de déploiement. |

L’agent charge uniquement les instructions pertinentes pour la section sur laquelle il travaille.

### Les Tools

Les *tools* sont les fonctions que l’agent peut appeler pour réaliser des actions concrètes.

| Catégorie | Exemple d’outil | Action |
|---|---|---|
| Lecture | `read_table_of_content` | Consulter le sommaire. |
| Lecture | `read_section` | Lire une section précise. |
| Écriture | `write_section` | Modifier une section. |
| Écriture | `append_to_section` | Ajouter du contenu. |
| Qualité | `run_pytest_coverage` | Vérifier la couverture des tests. |
| Qualité | `run_pylint` | Examiner la qualité du code. |
| Versioning | `commit_after_each_edit` | Enregistrer chaque modification. |
| Compilation | `compile_final_markdown` | Construire le document final. |

Ces outils sont prédéfinis et contrôlés. L’agent ne dispose pas d’un accès libre au terminal pour exécuter du code généré. 

## 5. Orchestration de l’agent et LangGraph

Le comportement de l’agent peut être représenté sous la forme d’un graphe de décisions.

```mermaid
flowchart TD
    A["Message utilisateur"] --> B["Agent IA"]
    B --> C["Chargement du Skill"]
    C --> D["Analyse de la section"]
    D --> E{"Informations suffisantes ?"}
    E -->|Non| F["Question de clarification"]
    F --> A
    E -->|Oui| G["Proposition de rédaction"]
    G --> H{"Validation nécessaire ?"}
    H -->|Oui| I["Validation humaine"]
    I -->|Refus| B
    I -->|Accord| J["Modification de la GAIN"]
    H -->|Non| J
    J --> K["Commit Git"]
    K --> L["Actualisation de l’interface"]
    L --> M["Mise à jour de la TODO-list"]
```

### Quelle est la place de LangGraph ?

LangGraph est un framework permettant de construire explicitement ce type de graphe, avec des étapes, des conditions, une mémoire persistante et des interruptions pour validation humaine. [Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/overview?utm_source=chatgpt.com)

Deux approches sont envisageables.

| OpenCode | LangGraph + Deep Agents |
|---|---|
| Harness déjà disponible | Orchestration personnalisable |
| Gestion intégrée des outils et permissions | Contrôle détaillé du graphe |
| Interactions avec les fichiers | Gestion explicite de l’état |
| Développement initial plus rapide | Plus grande maîtrise du workflow |

Deep Agents apporte notamment des mécanismes de planification, de gestion du contexte et de délégation à des sous-agents au-dessus de LangGraph. [Docs by LangChain](https://docs.langchain.com/oss/python/deepagents/overview?utm_source=chatgpt.com)

**Ma recommandation pour le projet** est de commencer avec OpenCode comme moteur principal, conformément au prototype envisagé, et de reprendre les principes de LangGraph et Deep Agents pour la gestion de l’avancement. Ajouter un deuxième orchestrateur dès le départ complexifierait inutilement l’architecture.

## 6. Mémoire et TODO-list

Une GAIN pouvant dépasser 50 pages, transmettre l’intégralité du document au LLM à chaque interaction serait coûteux et risquerait de saturer sa fenêtre de contexte.

L’idée est de maintenir une TODO-list persistante qui représente l’avancement de la documentation.

| Section | Statut | Information manquante |
|---|---|---|
| 1.1 Business description | 🟢 Terminée | — |
| 2.2 Training data | 🟢 Terminée | — |
| 2.5 Evaluation strategy | 🟠 En cours | Justification du découpage temporel |
| 2.6 Evaluation metric | 🟠 En cours | Justification du F1 pondéré |
| 3.5 Data leakage | ⚪ À faire | — |
| 4.4 Deployment architecture | ⚪ À faire | — |

L’agent peut ainsi retrouver rapidement le travail restant, charger uniquement les sections nécessaires et éviter de poser plusieurs fois les mêmes questions.

Cette approche peut être complétée par une compression des anciennes conversations et une limitation de la taille des résultats retournés par les outils. GAIN-kit - Travaux.pptx

## 7. Gestion des utilisateurs, sessions et datasets Domino

Chaque utilisateur dispose de son propre espace de travail et d’une GAIN active dans le périmètre initial.

```mermaid
flowchart TD
    A["Utilisateur A"] --> F["Application Streamlit"]
    B["Utilisateur B"] --> F
    F --> C["Identification et contrôle des accès"]
    C --> S1["Session A"]
    C --> S2["Session B"]
    S1 --> D1["Dataset A<br>GAIN.md et versions"]
    S2 --> D2["Dataset B<br>GAIN.md et versions"]
    S1 --> P["Dataset protégé du projet<br>Historique et progression"]
    S2 --> P
```

### Déroulement d’une connexion

1. L’utilisateur ouvre l’application Domino.
2. Streamlit récupère son identité.
3. Le serveur vérifie ses permissions via l’API Domino.
4. L’application retrouve son dataset et sa session.
5. Elle charge sa GAIN existante ou initialise une trame vierge.
6. L’agent récupère l’historique et l’avancement des sections.
7. L’utilisateur reprend son travail là où il s’était arrêté.

### Organisation du stockage

| Emplacement | Contenu |
|---|---|
| Dataset utilisateur | GAIN Markdown, versions Git et documents autorisés. |
| Dataset protégé du projet | Conversations, identifiants de session et TODO-lists. |
| GitLab | Code source, configuration, prompts, skills et outils. |

Le prototype prévoit un serveur OpenCode partagé avec un répertoire de travail associé à chaque utilisateur. GAIN-kit_Architecture_Niveau_3.pptx

**Point de vigilance important.** OpenCode précise que ses permissions ne constituent pas une isolation de sécurité. Pour une utilisation multi-utilisateur en production, je recommande donc d’isoler les environnements d’exécution par utilisateur ou projet, tout en mutualisant l’interface et le service LLM. [GitHub](https://github.com/anomalyco/opencode/security?utm_source=chatgpt.com)

## 8. Human in the Loop et gestion des modifications

L’utilisateur doit pouvoir contrôler le niveau d’autonomie accordé à l’agent.

| Action | Comportement proposé |
|---|---|
| Lecture d’une section | Automatique |
| Identification d’informations manquantes | Automatique |
| Correction orthographique | Automatique, si autorisée |
| Reformulation d’un paragraphe | Validation configurable |
| Modification d’une justification scientifique | Validation humaine |
| Suppression d’une section | Validation explicite |

Chaque modification effective déclenche un commit Git permettant de consulter les différences et de revenir à une version précédente.

Le data scientist reste responsable de la validation scientifique finale.

## 9. Observabilité avec Phoenix

Phoenix permettrait à l’équipe de développement de comprendre le comportement de l’agent et d’identifier les problèmes rencontrés.

Les principaux éléments à observer seraient :

- Les appels au LLM et aux outils.
- Les temps de réponse.
- La consommation de tokens.
- Les erreurs d’exécution.
- Les demandes de clarification répétitives.
- Les modifications refusées par les utilisateurs.

Ces traces, après filtrage des informations sensibles, permettraient d’améliorer progressivement les prompts, les skills et les outils. Phoenix fournit les mécanismes de traçage et d’évaluation nécessaires à cette analyse. [Phoenix](https://arize.com/docs/phoenix/?utm_source=chatgpt.com)

L’amélioration resterait pilotée par l’équipe de développement. L’agent de niveau 3 ne s’auto-améliore pas pendant son utilisation.

---

## 10. Synthèse de la solution envisagée

| Besoin | Solution technique |
|---|---|
| Interface utilisateur | Streamlit |
| Hébergement | Domino App |
| Identification et permissions | Domino API |
| Agent et harness | OpenCode |
| Orchestration personnalisée éventuelle | LangGraph |
| Intelligence artificielle | LLM interne |
| Infrastructure de calcul | GPU mutualisés |
| Expertise métier | Skills par section |
| Actions de l’agent | Tools prédéfinis |
| Mémoire conversationnelle | Sessions persistantes |
| Suivi de l’avancement | TODO-list |
| Gestion du contexte | Lecture ciblée et compression |
| Stockage | Domino Datasets |
| Format documentaire | Markdown |
| Historique des modifications | Git |
| Validation humaine | Human in the Loop |
| Observabilité | Phoenix |
| Gestion du code source | GitLab |

**En résumé**, GAIN-kit serait une application agentique hébergée sur Domino, permettant à chaque data scientist de construire progressivement sa documentation à travers une conversation avec un assistant spécialisé. Celui-ci dispose d’une mémoire persistante, de connaissances spécifiques à chaque section et d’outils contrôlés pour modifier le document, tout en maintenant la traçabilité des changements et la supervision humaine.
