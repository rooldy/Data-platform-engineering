# Roadmap : de la plateforme DataOps à l’assistant GenAI

Programme pratique de 35 semaines · Version 2.1 · Décembre 2026

| Paramètre | Décision |
|---|---|
| Durée cible | 35 semaines, avec prolongation possible si un livrable n’est pas maîtrisé |
| Rythme | 3 à 4 heures par semaine (environ 105 à 140 heures) |
| Approche | 3 applications complémentaires dans un seul dépôt GitHub (`data-platform-engineering`) |
| Cloud principal | **Provisoire** : GCP, Azure ou AWS, confirmé au jalon 1 d’après les offres lues |
| Entrepôt de données | **Un seul** pour dbt et Terraform. Décision à prendre avant le module B (voir encadré ci-dessous) |
| Règle de progression | Un seul module actif à la fois ; validation du livrable avant de poursuivre |

Objectif : savoir concevoir, développer, tester, déployer et maintenir une plateforme de données et une application GenAI.

> **Décision à prendre avant la semaine 5 : quel entrepôt de données ?**
> - **Snowflake** : vous le connaissez déjà, ce qui évite d’apprendre un second outil. Son essai gratuit est limité dans le temps : vérifiez sa durée actuelle sur le site de Snowflake et regroupez les modules B et C si elle est courte.
> - **BigQuery** : cohérent si GCP devient la cible. Vérifiez ses conditions gratuites actuelles.
> - Par défaut : Snowflake, tant que le cloud n’est pas confirmé. Notez le choix dans le Journal.

---

## 1. Vision et principes

- Un seul module est actif à la fois ; les autres restent dans le backlog.
- Un module est terminé lorsque le livrable fonctionne **et** que sa preuve est documentée dans le README (résultat de CI, schéma, tests, scores ou démonstration).
- Le rythme de 3 à 4 heures par semaine est une cible, pas une contrainte rigide. Si un sujet demande plus de temps, le calendrier est décalé plutôt que de valider superficiellement.
- Les exercices et prototypes servent le projet fil rouge : pas de multiplication de projets indépendants.
- Utiliser uniquement des données publiques, synthétiques ou personnelles non sensibles ; jamais de données de l’employeur.
- Définir une limite de dépense avant tout appel à un fournisseur de modèles. Ne jamais commiter de clés, tokens ou secrets.
- Réutiliser l’environnement local existant lorsque c’est possible. Ne pas remplacer un docker-compose fonctionnel ni modifier l’environnement global sans nécessité.

## 2. Architecture cible et applications

| Phase | Période | Application | Livrable final |
|---|---|---|---|
| 1. DataOps | S1 à S17 | App 1 : plateforme DataOps | Pipeline testé, orchestré, déployable, contrôles qualité, alertes et infrastructure reproductible |
| 2. RAG | S18 à S25 | App 2 : pipeline RAG industrialisé | API FastAPI répondant avec sources, indexation incrémentale et évaluation chiffrée |
| 3. Agent | S26 à S35 | App 3 : assistant à deux outils | Agent SQL + RAG, sécurisé, évalué, déployé et supervisé |

Organisation indicative du dépôt :

```
data-platform-engineering/
├── dags/          # DAGs Airflow
├── dbt/           # Projet dbt : staging, intermediate, marts
├── app/           # API FastAPI, RAG et agent
├── eval/          # Jeux de référence et rapports d’évaluation
├── infra/         # Terraform et configuration cloud
├── tests/         # Tests Python, DAGs et intégration
├── docker/        # Fichiers et configuration Docker
├── docs/          # Architecture, décisions, incidents, procédures
├── .github/       # Workflows CI/CD
└── README.md
```

La structure peut être adaptée au fil du projet. Les composants propres à une source de données (ingestion, staging, tests, questions de référence et prompts) restent isolés pour faciliter son remplacement.

## 3. Calendrier général

| Semaines | Module | Compétences et résultat attendu |
|---|---|---|
| S1 à S4 | A. Git, Python, CI/CD | Git et PR, Python propre, pytest, Ruff, pre-commit, GitHub Actions, Docker Compose, tests de DAGs |
| S5 à S8 | B. dbt + entrepôt | RAW, staging, intermediate, marts, tests, documentation, lineage, incrémental, snapshot, slim CI |
| S9 à S11 | C. Terraform | Infrastructure as Code, environnements, rôles, grants, state distant, plan/apply contrôlés |
| S12 à S14 | Q. Qualité, observabilité, fiabilité | Contrôles, data contracts, quarantaine, idempotence, backfill, alertes, lineage, post-mortem |
| S15 à S16 | K. Kubernetes (initiation) | Cluster local, Pods, Deployments, Jobs, CronJobs, KubernetesPodOperator, notions de Helm |
| S17 | Jalon 1 | Finition de la plateforme DataOps, bilan, décision cloud confirmée |
| S18 à S19 | D. LLM + FastAPI | Appels de modèles, Pydantic, timeouts, retries, tests simulés, coûts |
| S20 à S22 | E. RAG | Chunking, embeddings, pgvector, indexation incrémentale, contrôles, réponses sourcées |
| S23 à S24 | V. Évaluation et traces | Jeu de référence, métriques RAG, traces, non-régression, rapport avant/après |
| S25 | Jalon 2 | Décision : agent, MLOps ou arrêt avec profil Data Engineer + RAG |
| S26 à S28 | Ag. Agents | Agent LangGraph à deux outils, SQL en lecture seule, RAG, limites, évaluation du choix d’outil |
| S29 à S31 | G. Déploiement LLMOps | Conteneurisation, CI/CD, versionnement des prompts, monitoring, coûts, rollback |
| S32 à S33 | Cl. Cloud | Déploiement, Terraform réutilisé, secrets, budget, test de bout en bout |
| S34 à S35 | Jalon 3 | Projet vitrine, démo de 5 minutes, documentation, préparation aux entretiens |

---

## 4. Détail des modules et critères de validation

### A. Git, Python et CI/CD (S1 à S4)

Objectif : une base de code maintenable et une chaîne de validation automatique dès les premières contributions.

Découpage conseillé :
- **S1** : Git (cycle complet, branches, PR, conflits) et Python propre (voir note ci-dessous).
- **S2** : pytest, Ruff, pre-commit et détecteur de secrets.
- **S3** : CI GitHub Actions (lint, tests, build Docker).
- **S4** : Docker Compose avec Airflow et PostgreSQL, tests de DAGs, protection de `main`.

Tâches :
- [ ] Réviser le cycle Git : working directory, staging area, commit, push/pull, branches, merge, conflits, Pull Requests.
- [ ] Vérifier les bases Python utiles au projet (modules, imports, exceptions, type hints, variables d’environnement) ; ne creuser que ce qui pose problème.
- [ ] Utiliser un environnement virtuel sans modifier le Python global.
- [ ] Configurer Ruff, pre-commit et un détecteur de secrets.
- [ ] Écrire une fonction de transformation et des tests pytest : valeurs manquantes, doublons, cas limites.
- [ ] Créer une CI GitHub Actions : lint, tests et build Docker sur Pull Request.
- [ ] Intégrer Docker Compose avec Airflow et PostgreSQL, en préservant les services locaux existants.
- [ ] Tester le chargement des DAGs (DagBag) : imports, paramètres essentiels, retries, absence de cycles.
- [ ] Protéger `main`, créer une Pull Request volontairement défectueuse, puis la corriger.

**Livrable** : une Pull Request bloquée par la CI, corrigée puis fusionnée.
**Validation** : expliquer le rôle de Git, de la CI, des tests Python, et pourquoi un DAG peut être testé sans exécuter tout son workflow.

### B. dbt + entrepôt de données (S5 à S8)

Objectif : des transformations SQL versionnées, testées, documentées et traçables.

- [ ] Charger un jeu de données public ou synthétique dans un schéma RAW.
- [ ] Déclarer les sources et un test de fraîcheur ; construire staging, intermediate et marts.
- [ ] Ajouter des tests génériques et au moins un test singulier SQL.
- [ ] Générer la documentation et lire le graphe de lineage.
- [ ] Construire un modèle incrémental et vérifier qu’une seconde exécution ne crée pas de doublons.
- [ ] Créer un snapshot sur une dimension et expliquer l’historisation.
- [ ] Découvrir la slim CI : modèles modifiés, schéma isolé par PR, defer.
- [ ] Déclencher dbt depuis Airflow (BashOperator ; Cosmos optionnel).

**Livrable** : une PR modifiant un modèle dbt et ne reconstruisant que les modèles concernés.
**Validation** : expliquer `state:modified+`, defer, les tests et l’isolation des environnements.

Précaution : vérifier les conditions de l’offre d’essai de l’entrepôt choisi avant de l’activer. Si nécessaire, commencer dbt en local (PostgreSQL ou DuckDB) puis transférer le projet.

### C. Terraform (S9 à S11)

Objectif : décrire l’infrastructure comme du code et la rendre reproductible.

- [ ] Découvrir providers, resources, variables, outputs, modules.
- [ ] Configurer le provider de l’entrepôt avec une authentification par clé, sans exposer la clé privée.
- [ ] Créer des environnements dev et prod, des ressources de calcul à arrêt automatique et un contrôle de budget.
- [ ] Définir rôles, grants et privilèges, y compris sur les futurs objets.
- [ ] Utiliser un state distant sécurisé ; ne jamais commiter le state ni les secrets.
- [ ] Créer un module d’environnement réutilisable.
- [ ] Automatiser fmt, validate et plan dans la CI ; réserver apply à une étape approuvée.
- [ ] Simuler une dérive manuelle et analyser le plan.

**Livrable** : un environnement reproductible et un plan examiné avant application.
**Validation** : expliquer le state, la dérive, le plan et pourquoi apply est contrôlé.

### Q. Qualité, observabilité et fiabilité (S12 à S14)

Objectif : prévenir, détecter et traiter les incidents de données.

- [ ] Classer les contrôles : fraîcheur, volume, schéma, validité, unicité, distribution.
- [ ] Utiliser Soda Core ou Great Expectations sur RAW, en complément des tests dbt sur les marts.
- [ ] Définir des sévérités : blocage du DAG ou simple notification.
- [ ] Décrire un data contract en YAML et le valider automatiquement.
- [ ] Mettre en quarantaine les lignes invalides au lieu de les perdre silencieusement.
- [ ] Simuler trois incidents : colonne renommée, fichier vide, doublons.
- [ ] Démontrer l’idempotence après trois relances et réaliser un backfill sur 30 jours.
- [ ] Configurer une alerte réelle, découvrir OpenLineage/Marquez, créer un tableau de bord simple.
- [ ] Rédiger un post-mortem factuel, sans recherche de coupable.
- [ ] Option : une demi-journée de comparaison Airflow / Dagster.

**Livrable** : une stratégie qualité, un tableau de contrôles et un post-mortem.
**Validation** : expliquer comment prévenir, détecter et réagir à une dérive.

### K. Kubernetes, initiation (S15 à S16)

Objectif : comprendre les concepts utiles dans les offres Data Platform, sans viser l’administration.

- [ ] Démarrer un cluster local (kind ou minikube).
- [ ] Manipuler Pods, Deployments, Jobs et CronJobs.
- [ ] Lancer une tâche Airflow avec KubernetesPodOperator.
- [ ] Découvrir Helm et lire un chart existant.

**Livrable** : une démonstration documentée d’une tâche exécutée dans un pod.
**Validation** : expliquer pourquoi isoler une tâche dans un pod plutôt que sur un worker classique.
**Limite** : deux semaines donnent une initiation pratique, pas une maîtrise de Kubernetes.

### Jalon 1 (S17) : finition et décision

- [ ] README avec schéma d’architecture, décisions techniques, commandes de lancement.
- [ ] Preuves : CI verte, tests, documentation dbt, plan Terraform, démonstration qualité.
- [ ] Bilan des compétences et reformulation honnête de réalisations pour le CV.
- [ ] Lecture de 5 à 8 offres récentes (DataOps, Data Engineering, IA) pour confirmer le cloud de la suite.
- [ ] Choix du cloud noté dans le Journal.

**Questions de décision** : qu’ai-je livré ? Qu’est-ce qui me motive ? Que demande le marché ?
**Options** : continuer vers l’IA, approfondir le DataOps, répondre à une offre, faire une pause.

### D. LLM + FastAPI (S18 à S19)

- [ ] Créer un service Python appelant une API de modèle, avec sortie structurée validée par Pydantic.
- [ ] Gérer timeouts, retries, erreurs et limites de taille.
- [ ] Suivre les tokens et les coûts ; configurer une limite de dépense.
- [ ] Tester avec des réponses simulées, pour que la CI ne dépende pas d’un appel réel.
- [ ] Exposer un endpoint FastAPI et documenter son contrat.

**Livrable** : un service d’extraction structurée testé automatiquement.
**Validation** : expliquer comment tester une application LLM sans appeler le fournisseur à chaque test.

### E. RAG (S20 à S22)

- [ ] Transformer tables et documents en passages (chunking).
- [ ] Générer des embeddings et les stocker dans PostgreSQL avec pgvector.
- [ ] Créer un DAG d’indexation incrémentale et idempotente.
- [ ] Contrôler la qualité des données avant indexation.
- [ ] Exposer une API qui répond en citant ses sources.
- [ ] Gérer mises à jour et suppressions de documents dans l’index.

**Livrable** : une API répondant à une question en langage naturel avec des sources identifiables.
**Validation** : expliquer le cycle de vie d’un document modifié ou supprimé.

### V. Évaluation et traces (S23 à S24)

- [ ] Créer un jeu de questions de référence avec réponses attendues et sources.
- [ ] Mesurer la qualité avec Ragas ou DeepEval.
- [ ] Collecter des traces avec Langfuse ou un outil équivalent.
- [ ] Ajouter une non-régression en CI lors des changements de prompt, de modèle ou de chunking.
- [ ] Comparer les résultats avant/après une modification.

**Livrable** : un rapport d’évaluation chiffré et reproductible.
**Validation** : expliquer les limites d’une évaluation automatique par un autre modèle.

### Jalon 2 (S25) : point de décision

Questions : qu’ai-je livré ? Le sujet me plaît-il encore ? Que demande le marché ?
Options : poursuivre vers l’agent, approfondir MLOps (MLflow), ou s’arrêter avec une plateforme DataOps et un RAG déjà présentables.

### Ag. Agents (S26 à S28)

- [ ] Construire un agent LangGraph avec deux outils : requêtes SQL sur les marts dbt et recherche dans l’index RAG.
- [ ] Limiter l’outil SQL à la lecture seule : rôle dédié, validation des requêtes, limite de volume.
- [ ] Fixer des limites d’étapes et de coût ; tracer les décisions.
- [ ] Évaluer le choix de l’outil sur un jeu de questions.
- [ ] Ajouter des tests de base contre les injections de prompt et les instructions présentes dans les documents.

**Livrable** : un agent évalué dont les réponses et choix d’outils sont traçables.
**Validation** : expliquer quand SQL ou RAG est le bon outil, et comment mesurer une mauvaise sélection.

### G. Déploiement LLMOps (S29 à S31)

- [ ] Conteneuriser l’API et automatiser son déploiement par CI/CD.
- [ ] Versionner prompts et configurations.
- [ ] Suivre coûts, latence, erreurs et disponibilité ; configurer des alertes.
- [ ] Tester un rollback à partir d’une release volontairement défectueuse.
- [ ] Éviter de journaliser des données sensibles ou des secrets.

**Livrable** : procédure de déploiement et de rollback, avec tableau de bord des coûts et de la latence.
**Validation** : décrire un incident de bout en bout, de la détection à la reprise.

### Cl. Cloud (S32 à S33)

Objectif : mettre l’application en ligne sur le cloud confirmé au jalon 1, sous réserve de coûts et de quotas compatibles.

- [ ] Déployer sur un service adapté au projet et au budget.
- [ ] Réutiliser Terraform lorsque c’est pertinent.
- [ ] Gérer les secrets avec le service du cloud.
- [ ] Configurer des alertes de budget et des contrôles d’accès minimaux.
- [ ] Exécuter un test de bout en bout après déploiement.

**Livrable** : application accessible en ligne et procédure pour recréer l’environnement.
**Alternative** : si le coût ou les quotas sont trop élevés, produire une démonstration locale reproductible et documenter le plan de déploiement cloud.

### Jalon 3 (S34 à S35) : projet vitrine

- [ ] README global présentant les trois applications et leurs liens.
- [ ] Démonstration de 5 minutes : incident injecté, détection, alerte, reprise, puis question à l’agent.
- [ ] Réponses orales préparées aux questions d’entretien, appuyées sur le projet.
- [ ] CV et LinkedIn mis à jour avec des résultats vérifiables, sans surévaluer le niveau.

**Questions de décision** : qu’ai-je livré ? Que veux-je faire ensuite ? Quelle offre ou quelle direction le dépôt soutient-il le mieux ?

---

## 5. Stack technique de référence

| Domaine | Technologies | Rôle |
|---|---|---|
| Langage | Python, SQL | Ingestion, logique applicative, transformations |
| Versionnement | Git, GitHub | Historique, branches, Pull Requests |
| Qualité du code | Ruff, pre-commit, pytest | Lint, hooks, tests automatisés |
| Conteneurs | Docker, Docker Compose | Environnement reproductible |
| Orchestration | Apache Airflow | Planification, dépendances, retries, alertes |
| Transformation | dbt Core | Modèles SQL, tests, documentation, lineage |
| Entrepôt de données | Snowflake **ou** BigQuery (un seul, voir encadré) | Stockage et calcul analytique |
| Infrastructure | Terraform | Infrastructure as Code |
| Qualité des données | dbt tests + Soda Core ou Great Expectations | Contrôles à différentes couches |
| Backend | FastAPI, Pydantic | API et validation des sorties |
| RAG | PostgreSQL, pgvector | Index vectoriel et recherche |
| Agents | LangGraph | Agent avec outils SQL et RAG |
| Évaluation / traces | Ragas ou DeepEval ; Langfuse ou équivalent | Mesure de qualité et observabilité LLM |
| Cloud | À confirmer au jalon 1 | Déploiement et services managés, selon budget |

## 6. Sécurité, coûts et bonnes pratiques

- Ne jamais utiliser de données confidentielles ou internes à un employeur.
- Ne jamais commiter de fichier `.env`, clé privée, token, mot de passe, state Terraform ou donnée personnelle.
- Utiliser des permissions minimales (least privilege), notamment pour l’agent SQL.
- Limiter les requêtes SQL, les volumes retournés, le nombre d’étapes de l’agent et les dépenses de modèles.
- Privilégier les tests simulés en CI ; réserver les appels réels aux tests contrôlés.
- Prévoir une procédure de suppression des ressources cloud après les exercices.
- Documenter les limites connues et ne pas présenter une initiation comme une expertise.

## 7. Méthode de travail hebdomadaire

| Temps indicatif | Activité | Résultat |
|---|---|---|
| 30 à 45 min | Lire la notion et comprendre le problème | Notes courtes, objectifs précis |
| 1 h 30 à 2 h | Implémenter dans le dépôt | Code ou configuration fonctionnelle |
| 30 à 45 min | Tester et corriger | Preuve de fonctionnement |
| 15 à 30 min | Documenter et commiter | README/Journal à jour, commit clair |

Le découpage est indicatif : la priorité est la maîtrise du livrable, pas le respect mécanique du calendrier.

## 8. Backlog (facultatif)

- **Dataiku** (1 à 2 semaines) : valoriser l’expérience existante, comparer avec dbt et Airflow.
- **MLflow** : seulement si les offres ciblées ou un besoin concret le justifient.
- **Copilote d’incidents** : uniquement après le jalon 3, si le temps le permet.
- **Certification** (dbt ou SnowPro Core) : facultative, après le module B ou C ; priorité aux preuves pratiques.
- **Airflow / Dagster** : courte exploration, sans remplacer le fil conducteur Airflow.

## 9. Journal de progression et décisions

| Date | Module / livrable | Preuve ajoutée | Décision / difficulté |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## 10. Point de départ : reprise du programme

Le dépôt GitHub `Data-platform-engineering` existe déjà et son premier commit a été poussé. Le travail avait commencé sur le cycle Git.

- [ ] Vérifier `git status` et confirmer que le dépôt est propre.
- [ ] Terminer la leçon Git : `git diff`, `git diff --staged`, premier commit, historique et push.
- [ ] Créer une branche de travail, faire une modification, ouvrir une Pull Request et pratiquer un merge.
- [ ] Compléter les bases Python nécessaires au premier pipeline avant d’ajouter les workflows CI.
- [ ] Ne pas recommencer la configuration GitHub déjà fonctionnelle ; la consolider et la documenter.

Principe directeur : construire peu à peu, prouver chaque compétence, documenter chaque décision.
