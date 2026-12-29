---
title: "Qu'est-ce que le développement piloté par l'observabilité (ODD)"
date: 2026-12-26T15:00:00+08:00
draft: false
translationKey: observability-driven-development
summary: "Le développement piloté par l'observabilité (ODD) intègre les preuves de production directement dans le cycle de développement : définir d'abord les questions et les données nécessaires, livrer l'instrumentation avec le code, vérifier par des signaux réels après mise en production et réinjecter les constats dans l'itération suivante. Cet article détaille sa boucle, ses limites et les raisons pour lesquelles il compte encore davantage à l'ère du développement assisté par IA."
tags: [observability-driven-development, odd, ai-coding, engineering-culture, observability]
categories: [deep-dive]
---

## En une phrase

Le développement piloté par l'observabilité (*Observability-Driven Development*, ODD) consiste à décider, avant même d'écrire le code, comment vous observerez son comportement une fois en production.

Concrètement : lister les questions auxquelles ce changement doit permettre de répondre, identifier les champs nécessaires, écrire l'instrumentation en même temps que la fonctionnalité, puis vérifier vos hypothèses avec des données réelles après le déploiement avant de décider quoi corriger ensuite. Le comportement en production devient une entrée du développement, et non un simple rapport d'exploitation reçu après coup.

## Partir de la séparation entre développement et surveillance

Un schéma très répandu consiste à développer et déployer une fonctionnalité, puis à laisser l'exploitation ajouter surveillance et alertes après coup — souvent seulement une fois qu'un incident survient.

Cela fonctionne pour des systèmes simples. Mais dans les systèmes distribués, de nombreuses pannes naissent de conditions qui ne se rencontrent qu'en production : trafic réel, volumétrie de données, instabilités en aval, cohabitation de versions. Les environnements de test ne peuvent pas tout reproduire. Ces « inconnues inconnues » passent à la fois à travers les tests et à travers les alertes sur seuils.

L'ODD inverse l'ordre des choses : l'observabilité commence dès la conception, et le développeur qui écrit le code est aussi responsable de pouvoir observer comment il se comporte en production.

## Ce qu'est réellement l'ODD

Le terme est apparu vers 2018–2019, dans le sillage des systèmes distribués et des pratiques DevOps. Il se distingue de la surveillance traditionnelle :

- La surveillance intervient après la mise en production, en guettant des pannes connues à partir de seuils imaginés à l'avance.
- L'ODD décrit le comportement du système au moyen d'événements structurés, puis exploite ces événements pour explorer des problèmes que personne n'avait anticipés — une forme de « test orienté événements » en production.

Le mot « piloté » recouvre deux aspects : les questions déterminent quelles données collecter (instrumentation guidée par les données), et les données de production déterminent si une fonctionnalité marche réellement (décisions fondées sur des preuves), au lieu de considérer « tests verts, pas d'erreurs » comme la ligne d'arrivée. C'est le même principe que dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/), transformé en réflexe quotidien de développement.

## Une boucle : de la question à la revue

L'ODD est une boucle itérative en cinq étapes :

1. **Question** : que veux-je vérifier en priorité après le déploiement ? Par exemple : « la nouvelle route réduit-elle le taux de dépassement de délai ? »
2. **Données** : de quels champs a-t-on besoin ? Route, canal, code de statut, durée en aval, type d'erreur.
3. **Implémentation** : écrire l'instrumentation dans le code, puis la versionner, la relire en revue de code et la déployer avec la fonctionnalité.
4. **Exploitation** : interroger les données après le déploiement pour répondre à la question initiale.
5. **Revue** : les données suffisent-elles ? Faut-il ajouter des champs, ajuster les dimensions ou réviser le plan ? Puis recommencer la boucle.

Cette démarche s'associe naturellement aux [wide events](/fr/posts/wide-events/) : les questions définissent les champs, les champs forment un wide event, et tout recoupement devient possible à la requête. Le nommage des champs suit le standard [OpenTelemetry](/fr/posts/open-telemetry/) afin de ne pas réinventer la boucle à chaque service.

## Ce n'est pas « ajouter des tableaux de bord après la mise en production »

L'ODD ne consiste pas à construire des tableaux de bord une fois qu'un problème éclate. Les tableaux de bord ajoutés a posteriori reflètent surtout ce qu'on pensait utile de surveiller sur le moment et restent enfermés dans les problèmes déjà connus.

L'ODD mise sur l'anticipation : l'instrumentation est pensée dès la conception comme partie intégrante de la fonctionnalité, et la revue de code pose explicitement la question « comment vérifierons-nous ce changement en production ? ». Les champs évoluent au même rythme que le code ; tableaux de bord et alertes deviennent des sous-produits de requêtes sur des événements déjà disponibles, plutôt que des vues vides préparées à l'avance.

Autrement dit, on ne déploie pas seulement le code métier, mais aussi l'instrumentation qui permettra de vérifier qu'il se comporte comme prévu en production.

## ODD, TDD et SLO : différences et liens

Ces trois pratiques insistent toutes sur « fixer le critère d'abord, vérifier le retour ensuite », mais elles interviennent à des moments différents de la livraison.

Le TDD (*Test-Driven Development*, développement piloté par les tests) suit le cycle rouge–vert–refactorisation. Il agit avant la mise en production et répond à « le code respecte-t-il la spécification définie à l'avance ? » — des cas déterministes, rapides et reproductibles. L'ODD agit en production et répond à « comment le système se comporte-t-il réellement face au trafic et aux dépendances réels ? » — des inconnues, avec un retour qui prend la forme d'événements à interroger et interpréter, plutôt que d'assertions binaires réussite/échec.

| Dimension | TDD | ODD |
|---|---|---|
| Phase de retour | Avant déploiement (développement, tests) | Après déploiement (production) |
| Question traitée | Est-ce conforme à la spécification attendue ? | Que se passe-t-il réellement en production ? |
| Forme du retour | Succès/échec, déterministe | Événements, métriques et traces à interroger et interpréter |
| Couverture | Scénarios anticipés à l'avance | Comportements et combinaisons imprévus |
| Artefact principal | Code de test | Instrumentation, événements, données interrogeables |

Les deux partagent la même racine : ce sont deux boucles courtes de rétroaction qui avancent la vérification en amont — les tests avant l'implémentation, le design d'observabilité avant la mise en production. Mais elles se complètent au lieu de s'opposer. Le TDD empêche les chemins connus de régresser ; l'ODD couvre la réalité de la production que les tests ne peuvent pas simuler. À l'inverse, une erreur qu'un test unitaire aurait repérée à peu de frais coûte beaucoup plus cher à découvrir par télémétrie une fois en production.

Les [SLO](/fr/posts/service-level-objectives/) occupent la troisième place : ils fixent les objectifs et l'étalon de mesure, pas une étape de vérification. L'ODD est le moyen quotidien de tenir un SLO : le SLO définit « taux de succès ≥ 99,9 % », et l'ODD collecte ce taux et vérifie si le nouveau code l'a affecté. Sans SLO, les questions de l'ODD dérivent ; sans ODD, le SLO manque d'une source de données stable.

Dans le cycle de livraison, chaque étape joue un rôle précis : le TDD protège les chemins connus avant la mise en production, le déploiement livre les changements, l'ODD montre le comportement réel une fois en service, et le SLO s'appuie sur le budget d'erreur pour décider s'il faut suspendre les livraisons. L'IA peut aider à écrire des tests et à ajouter de l'instrumentation, mais décider quoi vérifier, quels champs collecter et quel niveau de fiabilité viser reste à la charge des humains.

## Un exemple concret

Un service de paiement déploie une nouvelle route vers un canal. L'approche classique consiste à développer, tester, mettre en production, puis attendre d'éventuelles alertes.

Avec l'ODD :

- Avant de coder, on formule les questions : le taux de succès de la nouvelle route est-il meilleur ? Qu'en est-il des dépassements de délai et de la latence p95 ? Les échecs se concentrent-ils sur un canal ou une version ?
- On définit les champs et on les agrège dans un wide event — `payment.route`, `http.response.status_code`, `downstream.duration.ms` — versionné avec le code et vérifié en revue.
- On déploie sur un faible pourcentage du trafic, puis on découpe par route et par version : les dépassements de délai ont diminué, mais un canal sur la nouvelle version présente une série d'erreurs 502.
- Une trace pointe vers un cas limite du protocole de ce canal ; on corrige, on redéploie et l'on confirme le retour à la normale avec les mêmes données.

Aucune réclamation client, aucune instrumentation ajoutée dans l'urgence. Ces mêmes données alimentent le budget d'erreur du SLO.

## Ce que change le développement assisté par IA

Le codage assisté par IA automatise la partie « écriture du code » de la boucle. Auparavant, le volume de code produit était lié à la compréhension qu'en avait le développeur ; aujourd'hui, assistants et agents génèrent de grandes quantités de code, de tests et de commits en quelques minutes, accélérant la cadence des mises en production.

Deux conséquences en découlent : davantage de changements signifie une probabilité plus élevée de pannes et de combinaisons inédites ; et le code est désormais produit conjointement par des humains et des modèles, avec de larges pans qu'aucun ingénieur n'a écrits ligne par ligne, ce qui affaiblit l'intuition sur le fonctionnement interne quand un problème survient.

## L'angle mort du code généré par IA

Une étude parue en 2026 a demandé à des modèles de générer des services dans lesquels des pannes avaient été injectées. Le code s'exécutait et produisait quantité de journaux, mais seule une faible fraction des pannes injectées pouvait être localisée à partir des signaux émis ; même en demandant explicitement au modèle d'améliorer l'observabilité, les progrès restaient limités.

Cela rejoint l'expérience de terrain : l'IA gère bien le cas nominal, mais sait rarement où ni comment tracer les chemins d'exception. Ses journaux prennent souvent la forme de texte non structuré, sans trace ID ni contexte métier, et restent inexploitables en cas d'incident. L'IA augmente le volume de code produit, pas la qualité de l'observabilité. Ajoutez le non-déterminisme — une même demande peut produire des implémentations différentes — et le fait que les tests ne couvrent pas toutes les variantes : la télémétrie réelle de production devient la seule couche de vérification couvrant l'ensemble du comportement.

## L'observabilité comme couche de retour d'information pour les boucles IA

La boucle de développement devient :

```text
Planifier → Générer → Déployer → Tester → Observer → Réinjecter les observations dans le plan suivant
```

La première moitié est accélérée par l'IA ; ce qui suit le déploiement doit être rattrapé par l'observabilité. Lorsque des agents peuvent lire des traces, des journaux et des métriques pour ajuster l'itération suivante, la télémétrie devient leur signal d'autocorrection — des preuves structurées indiquant précisément quelle requête, quelle route, quel service aval et quel taux d'erreur sont en cause, plutôt qu'un message d'erreur qu'un humain doit réinterpréter.

Cela élève le niveau d'exigence pour l'instrumentation : des signaux destinés à l'IA doivent être structurés, nommés de manière cohérente et dotés d'un contexte complet, sans quoi l'agent se perd dans le bruit exactement comme un humain. Les conventions sémantiques, les wide events et la propagation de contexte prennent encore plus d'importance, car humains et machines lisent les mêmes faits interrogeables.

Sans couche d'observation fiable, faire tourner cette boucle en autonomie est dangereux : un agent peut itérer sur un retour erroné et amplifier un problème mineur en une modification massive. Il faut d'abord voir clair avant de le laisser modifier quoi que ce soit seul.

## Observer l'IA elle-même, et le nouveau rôle de l'ingénieur

L'ODD implique aussi d'observer l'agent lui-même : quels outils il appelle, quels fichiers il lit, combien de jetons il consomme, s'il franchit les limites fixées. L'approche prudente consiste d'abord à borner le rayon d'action — un responsable par tâche, un répertoire par espace de travail, validation explicite pour pousser sur des branches partagées — puis à suivre comportement et coûts par des métriques au regard de ces bornes.

Le rôle de l'ingénieur évolue. Écrire chaque ligne à la main n'est plus la valeur principale ; ce qui devient décisif, c'est de :

- définir ce qui constitue un succès et un échec ;
- concevoir des SLI/SLO et des modèles de champs exploitables aussi bien par les humains que par les machines ;
- lire les preuves pour juger si une modification générée par IA a amélioré le système ou introduit un risque ;
- fixer des garde-fous et des budgets aux agents.

À mesure que l'on passe moins de temps à écrire du code à la main, savoir formuler les bonnes questions et concevoir clairement les champs et les SLO devient plus déterminant ; les conventions d'instrumentation font désormais partie du travail de conception au même titre que les interfaces et les structures de données.

## Comment la mettre en œuvre

1. **Démarrer chaque besoin par une question à vérifier après mise en production**, ne serait-ce qu'une phrase ; si vous n'y arrivez pas, l'objectif de la livraison n'est pas encore clair.
2. **Intégrer l'instrumentation aux critères d'acceptation** : événements clés, champs et contexte de trace doivent être présents, sinon la tâche n'est pas terminée.
3. **Réutiliser les wide events et les conventions sémantiques** avec un nommage et une granularité unifiés — a fortiori lorsque ces données alimentent des agents IA.
4. **Vérifier dès le déploiement, à petite échelle** : interroger les données prévues juste après un déploiement canari, comme une étape systématique plutôt que d'attendre une alerte.
5. **Réinjecter les constats dans l'itération suivante** : compléter l'instrumentation s'il manque des données, réviser les hypothèses si le diagnostic était faux.
6. **Encadrer le code généré par IA** : exiger des événements structurés avec contexte de trace dans les standards de codage et les instructions aux agents ; donner aux agents des outils de requête pour s'autocorriger, tout en conservant une validation humaine pour les changements critiques.

## Idées reçues courantes

- **L'ODD se résume à ajouter plus de surveillance et de tableaux de bord** : les tableaux de bord sont un résultat ; le cœur de la démarche réside dans les questions posées en amont, l'instrumentation livrée avec le code et les décisions fondées sur les preuves.
- **Si l'IA écrit le code, les humains n'ont plus besoin d'observabilité** : plus le code est généré et non déterministe, plus les preuves issues de la production sont indispensables.
- **L'instrumentation automatique règle tout toute seule** : elle couvre les frameworks standard ; les chemins d'exception et les champs métier exigent toujours une conception délibérée.
- **L'ODD est réservée aux grandes entreprises** : une petite équipe peut l'adopter avec des outils légers, simplement en prenant l'habitude de formuler les questions avant d'instrumenter.
- **L'ODD remplace les tests** : les tests sécurisent les chemins connus, l'ODD traite les combinaisons imprévues en production ; les deux se complètent.
- **L'observabilité est l'affaire de l'exploitation** : l'ODD la replace dans les mains des développeurs — celui qui écrit le code doit pouvoir observer son comportement en production.

## En résumé

L'ODD fait remonter la boucle « question–instrumentation–vérification–revue » dès la phase de développement, afin que les données réelles de production guident les changements suivants. Elle complète les tests et fournit une base de données fiable aux SLO. Avec l'IA, le code est produit plus vite et devient plus difficile à relire ligne par ligne ; la télémétrie de production devient alors le repère commun pour vérifier les modifications et encadrer les agents. Il faut d'abord voir clairement comment le système se comporte avant d'automatiser les changements de code.

Les prochains articles porteront sur la propagation de contexte et l'échantillonnage, le lien entre journaux structurés et wide events, l'exploitation du Collector en production et la gouvernance de l'observabilité des agents IA.

## Pour aller plus loin

- [Martin Fowler — TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [InfoQ — Observability-Driven Development (édition chinoise)](https://www.infoq.cn/article/l*miqlqk3jkagq2bsivt)
- [Can Large Language Models Generate Observability-Aware Code? (arXiv, 2026)](https://arxiv.org/html/2607.05785)
- [Thoughtworks — What agents do when you're not looking](https://www.thoughtworks.com/insights/blog/generative-ai/what-agents-do-when-you-arent-looking)
- [OpenTelemetry Docs](https://opentelemetry.io/docs/concepts/)
