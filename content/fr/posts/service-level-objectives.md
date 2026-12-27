---
title: "Qu'est-ce qu'un SLO"
date: 2026-12-26T14:00:00+08:00
draft: false
translationKey: service-level-objectives
summary: "Un SLO est un engagement de fiabilité quantifié assorti d'une fenêtre temporelle. Cet article part des limites des alertes sur seuils, clarifie SLI, SLO et SLA, explique les budgets d'erreur et les alertes sur taux de consommation (burn rate), et montre comment un service de paiement définit concrètement ses SLI et ses SLO."
tags: [slo, error-budget, reliability, alerting, observability]
categories: [deep-dive]
---

## En une phrase

Un SLO (*Service Level Objective*, objectif de niveau de service) est un **objectif de fiabilité mesurable assorti d'une fenêtre temporelle**, par exemple : « sur 30 jours glissants, au moins 99,9 % des requêtes réussissent et la latence p95 reste inférieure à 300 ms ».

Ce n'est ni un slogan ni une simple ligne rouge sur un tableau de bord. Il transforme la question « le service est-il suffisamment fiable ? » en un chiffre, et structure les décisions autour de ce chiffre. Un SLO mesure la qualité réellement perçue par les utilisateurs, pas le niveau de charge des machines.

## Partir du problème des alertes

Beaucoup d'équipes découvrent la gestion de la fiabilité par les alertes — et commencent souvent par en souffrir.

CPU au-dessus de 80 %, disque au-dessus de 85 %, latence au-dessus de 200 ms, taux d'erreur au-dessus de 1 % : les règles s'empilent et les réveils nocturnes se multiplient. La plupart de ces alertes ne signifient pas qu'un utilisateur a réellement été affecté. Le CPU peut grimper pendant un traitement par lots, un disque saturé peut appartenir à une machine dont le trafic a déjà basculé ailleurs, et un bref pic de latence peut passer complètement inaperçu.

À l'inverse, lors d'un véritable incident, ces alertes ne disent ni quelle est sa gravité réelle ni quelle marge il reste. On se retrouve avec un objectif de « 99,99 % de disponibilité par an » sorti du chapeau, sans aucune idée de son coût ni de ce qui se passe lorsqu'il n'est pas tenu.

Un SLO répond précisément à ce problème : définir ce que « satisfaisant » signifie pour les utilisateurs et où commence l'inacceptable, le fixer par un chiffre, puis faire tourner alertes et décisions autour de ce repère.

## SLI, SLO et SLA

Ces trois sigles sont souvent employés comme synonymes, alors qu'ils forment trois niveaux distincts :

- **SLI (*Service Level Indicator*, indicateur de niveau de service)** : une mesure de fiabilité, comme la proportion de requêtes réussies, la latence p95 ou le nombre de tâches traitées correctement par minute. C'est la grandeur mesurée.
- **SLO (*Service Level Objective*, objectif de niveau de service)** : la cible que le SLI doit atteindre sur une fenêtre temporelle donnée, par exemple « disponibilité ≥ 99,9 % sur 30 jours glissants ». C'est le seuil de réussite interne.
- **SLA (*Service Level Agreement*, accord de niveau de service)** : un engagement formel, généralement contractuel, envers les clients, assorti de compensations (avoirs ou remboursements) en cas de non-respect. C'est l'engagement à conséquences.

La relation est directe : on mesure avec les SLI, on fixe les objectifs internes avec les SLO, et l'on inscrit la promesse externe dans le SLA. Le SLO est généralement plus strict et plus précis que le SLA afin de conserver une marge de sécurité face à l'engagement externe. Un SLA à 99,95 % s'accompagne par exemple d'un SLO interne plus exigeant — gardez à l'esprit que plus le pourcentage est faible, plus l'objectif est souple.

En résumé : le SLI est la règle graduée, le SLO est la note minimale attendue, et le SLA est le contrat signé avec les clients.

## Choisir de bons SLI

La moitié de la qualité d'un SLO tient au choix du SLI. Une erreur fréquente consiste à utiliser des métriques d'infrastructure comme SLI : utilisation CPU, I/O disque, mémoire. Elles sont utiles, mais elles décrivent l'état des machines, pas l'expérience utilisateur. Un service peut très bien répondre correctement avec un CPU à 100 %, ou échouer avec un CPU presque inactif à cause d'un dépassement de délai en aval.

Les meilleurs SLI partent du point de vue de l'utilisateur et prennent généralement la forme d'un ratio entre bons événements et total des événements :

- **Disponibilité** : requêtes réussies / total des requêtes. La notion de « succès » doit être définie avec soin : comptabiliser ou non les 5xx et certains codes d'erreur métier doit refléter ce que l'utilisateur perçoit réellement.
- **Latence** : requêtes servies sous un seuil de latence / total des requêtes, par exemple « 95 % des requêtes répondent en moins de 300 ms ».
- **Taux d'erreur** : part des requêtes en échec, qui est le pendant exact de la disponibilité.
- **Débit** : tâches traitées correctement par unité de temps, courant pour les pipelines asynchrones.

Deux principes aident à garder le cap. D'abord, rester sobre et ciblé : deux ou trois SLI suffisent pour un service critique ; en accumuler des dizaines revient à n'avoir aucune priorité. Ensuite, s'assurer que l'indicateur est mesurable et collecté automatiquement — un SLI calculé à la main survit rarement plus d'un trimestre.

Il faut également distinguer les deux contextes. Les services orientés requêtes s'articulent autour du taux de succès et de la latence. Les pipelines de données n'ont pas de « requête utilisateur » : on regarde alors la fraîcheur et le débit, par exemple « le délai entre la production d'un message et sa mise à disposition en requête reste inférieur à cinq minutes ».

## À quel niveau fixer l'objectif

Le réflexe classique au début consiste à viser 99,99 %, voire 99,999 %. Or la fiabilité n'est pas une grandeur que l'on maximise isolément : c'est un équilibre entre satisfaction utilisateur et coût de maintenance.

Commencez par ce que les utilisateurs et le métier peuvent tolérer. Les parcours de paiement, de connexion et de commande sont très sensibles aux pannes et justifient des cibles exigeantes ; les rapports internes et les traitements hors ligne tolèrent sans difficulté quelques ralentissements ou nouvelles tentatives et n'ont pas besoin de quatre neufs. Regardez aussi l'historique : si le service tourne depuis longtemps à 99,92 %, exiger 99,99 % du jour au lendemain conduit à un dépassement permanent qui fait perdre toute crédibilité à l'objectif. Une démarche réaliste consiste à fixer une cible légèrement supérieure au niveau actuel, puis à la resserrer progressivement plutôt que de brûler les étapes.

Convertir ces pourcentages en temps d'indisponibilité rend le compromis très concret :

| Objectif de disponibilité | Indisponibilité tolérée sur 30 jours |
|---|---|
| 99 % | environ 7,2 heures |
| 99,9 % | environ 43 minutes |
| 99,95 % | environ 21,6 minutes |
| 99,99 % | environ 4,3 minutes |

99,9 % paraît tout proche de la perfection, à 0,1 % près, mais correspond à un budget d'environ 43 minutes d'indisponibilité par mois. Savoir si cela suffit est une décision que l'équipe doit prendre en connaissance de cause.

## Les budgets d'erreur : là où les SLO prennent tout leur sens

La notion complémentaire la plus précieuse est le **budget d'erreur** (*error budget*), dont le calcul est immédiat :

```text
Budget d'erreur = 1 − SLO
```

Pour un objectif de 99,9 %, le budget est de 0,1 % — soit environ 43 minutes d'indisponibilité (ou un volume équivalent de requêtes en échec) sur 30 jours. C'est la part d'imperfection que l'équipe est explicitement autorisée à consommer.

Avec un budget d'erreur, la tension entre vitesse de livraison et fiabilité dispose d'un arbitre objectif. Tant que le budget est confortable, on peut livrer de nouvelles fonctionnalités et faire évoluer l'architecture sereinement ; dès qu'il approche de l'épuisement, on gèle les changements risqués et l'on concentre l'effort sur la stabilité. Plutôt que de débattre à l'intuition de l'opportunité d'une mise en production, l'équipe regarde le budget restant : quelle part de risque peut-on encore se permettre ?

Le budget relie aussi le SLO aux données réelles. Ce n'est pas une estimation abstraite : il est calculé en continu à partir du SLI sur la fenêtre définie. Plus les requêtes échouent, plus le budget disponible diminue.

## Choisir la fenêtre temporelle

Un SLO doit impérativement être accompagné d'une fenêtre temporelle ; sans elle, « 99,9 % » ne veut rien dire — tenir ce chiffre sur une journée n'indique rien sur le mois entier.

Le choix le plus courant est une fenêtre glissante de 28 ou 30 jours, qui regarde à chaque instant les 28 ou 30 derniers jours écoulés. Elle évolue en douceur, évite l'effet de « remise à zéro » au changement de mois civil et correspond bien au cycle d'expérience mensuel des utilisateurs. Les fenêtres calendaires (mois ou trimestre civil) constituent une autre option : leurs bornes nettes facilitent les rapports externes, mais un incident mineur en début de mois pèse sur toute la période et le comportement reste rigide aux frontières.

Les fenêtres glissantes dominent en pratique. Une fenêtre plus longue rend le SLO plus difficile à dépasser mais ralentit la réaction des alertes ; une fenêtre plus courte est plus réactive mais se déclenche sur des soubresauts ordinaires. Ce compromis réapparaît directement au moment de concevoir l'alerting.

## Du SLO aux alertes : le taux de consommation (burn rate)

Beaucoup d'équipes définissent des SLO mais ne les utilisent jamais pour alerter, en continuant à s'appuyer sur des seuils CPU. C'est gaspiller l'intérêt du SLO. L'alerting piloté par les SLO surveille le **taux de consommation du budget d'erreur** (*burn rate*) :

```text
taux de consommation (burn rate) = taux d'erreur réel / taux d'erreur autorisé par le SLO
```

Un burn rate de 1 signifie que le budget se consomme exactement au rythme prévu ; au-dessus de 1, il se consomme plus vite que prévu ; plus le chiffre est élevé, plus l'incident est urgent. Si le taux d'erreur autorisé est de 0,1 % et que le taux actuel atteint 1 %, le burn rate est de 10.

Alerter directement sur « SLO dépassé » pose deux problèmes. Une fenêtre longue réagit trop tard au début d'un incident ; une fenêtre courte déclenche sur le bruit normal. L'approche éprouvée, popularisée par le *SRE Workbook*, est l'**alerting multi-fenêtres et multi-burn-rate** : on évalue une fenêtre longue pour confirmer la persistance et la gravité, couplée à une fenêtre courte pour que l'alerte se referme vite après rétablissement ; les deux doivent dépasser le seuil pour notifier.

Pour un SLO de 99,9 % sur 30 jours, les paramètres de départ classiques sont les suivants :

| Niveau d'alerte | Fenêtre longue | Fenêtre courte | Burn rate | Budget consommé au déclenchement |
|---|---|---|---|---|
| Astreinte (Page) | 1 heure | 5 minutes | 14,4× | environ 2 % |
| Astreinte (Page) | 6 heures | 30 minutes | 6× | environ 5 % |
| Ticket | 3 jours | 6 heures | 1× | environ 10 % |

Un burn rate de 14,4× signifie qu'à ce rythme, environ 2 % du budget mensuel part en fumée en une heure : un incident sérieux est en cours et justifie de réveiller l'astreinte immédiatement. Le seuil 6× correspond à environ 5 % sur une fenêtre plus longue et reste urgent. La règle 1× sur trois jours détecte l'érosion lente : « à cette allure, le budget sera épuisé avant la fin de la fenêtre », ce qui mérite un ticket plutôt qu'un appel en pleine nuit. Ces paramètres s'ajustent bien sûr à votre fenêtre de SLO et au rythme de votre équipe.

La nature des alertes change alors du tout au tout : il ne s'agit plus de « une ressource a dépassé un seuil », mais de « l'expérience utilisateur consomme trop vite le budget de fiabilité promis », et chaque alerte correspond à un impact réel.

## Un exemple concret

Reprenons le service de paiement. L'équipe définit deux SLO orientés utilisateur :

- **Disponibilité** : sur 30 jours glissants, taux de succès de `POST /v1/payments` ≥ 99,9 % (les 5xx et les codes d'erreur métier correspondant explicitement à un échec de paiement comptent comme des échecs) ;
- **Latence** : 95 % des requêtes de paiement servies en moins de 500 ms sur la même fenêtre.

Les données de SLI n'exigent aucun système supplémentaire. Les [wide events](/fr/posts/wide-events/) émis par le service de paiement contiennent déjà `http.response.status_code` et `duration.ms`, et les conventions sémantiques [OpenTelemetry](/fr/posts/open-telemetry/) assurent la cohérence des noms de champs entre services ; agréger le nombre de succès et le total par route au moment de la requête produit le SLI, permet de le comparer au SLO et donne le budget restant.

Lors de l'incident d'augmentation des échecs, la nouvelle version combinée à un dépassement de délai du canal porte les erreurs à 1 % — soit dix fois les 0,1 % autorisés, un burn rate d'environ 10. La règle 14,4× sur une heure ne s'est peut-être pas encore déclenchée, mais la règle 6× sur six heures alerte en premier ; l'ingénieur d'astreinte suit alors la méthode de [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/) — découper les métriques, basculer sur la Trace, lire les journaux — pour identifier le dépassement de délai du canal en aval. Après coup, la revue d'incident s'appuie sur la part exacte du budget SLO consommée et vérifie si la politique de gel des livraisons s'est déclenchée, plutôt que sur un vague ressenti de gravité.

## Comment les mettre en œuvre

**1. Commencer par un ou deux services critiques et leurs SLI.** Choisissez les parcours les plus sensibles pour l'utilisateur — paiement, connexion, commande. Documentez précisément ce qui compte comme un succès afin que chaque équipe calcule le même chiffre.

**2. Calibrer les objectifs sur l'historique.** Examinez le taux de succès et la latence réels des un ou deux derniers mois pour fixer une cible atteignable, puis resserrez-la de trimestre en trimestre.

**3. Réutiliser la télémétrie existante.** Dérivez les SLI des métriques ou des wide events déjà en place ; évitez de maintenir un pipeline statistique séparé pour les SLO, qui finirait inévitablement par diverger du pipeline principal.

**4. Définir une politique de budget d'erreur.** Autorisez un rythme normal d'itérations quand le budget est confortable ; gelez les livraisons risquées et planifiez des travaux de stabilisation lorsqu'il s'épuise. Convenez de cette règle à l'avance entre l'ingénierie et le métier, jamais en plein incident.

**5. Alerter sur le burn rate, selon la gravité.** Une consommation rapide déclenche l'astreinte ; une consommation lente ouvre un ticket. Utilisez plusieurs fenêtres pour réduire le bruit et vérifiez régulièrement que chaque alerte correspondait bien à un impact utilisateur.

**6. Réviser et ajuster en continu.** Une fois par trimestre, vérifiez si le SLO reste pertinent : resserrez-le s'il est trop lâche, assouplissez-le si l'équipe le dépasse sans cesse, et clarifiez toute définition de SLI ambiguë. Les SLO sont des documents vivants.

## Idées reçues courantes

- **« Un SLO est juste une ligne de seuil sur un tableau de bord. »** Un seuil relève de la surveillance ; un SLO associe un objectif, une fenêtre temporelle, un budget d'erreur et des règles de décision. L'un surveille une métrique isolée ; l'autre pilote la fiabilité globale sur une période.
- **« 99,99 % de disponibilité, c'est toujours mieux. »** Un objectif excessif paralyse les livraisons, alourdit les coûts et perd toute crédibilité s'il est inatteignable. Adaptez la cible aux besoins réels des utilisateurs et à l'état actuel du service.
- **« Le SLA, c'est le SLO. »** Le SLA est le contrat externe assorti de conséquences ; le SLO est l'objectif de pilotage interne. Utiliser directement le SLA comme objectif interne laisse trop peu de marge et prive l'équipe d'un budget d'erreur et d'un alerting bien calibrés.
- **« Le CPU et le disque peuvent servir de SLI. »** Ce sont des causes et des ressources, pas l'expérience utilisateur. Les métriques d'infrastructure conviennent aux alertes de capacité, mais ne doivent pas remplacer des SLI centrés sur les requêtes.
- **« Définir un SLO empêche les pannes. »** Il n'empêche pas les défaillances ; il mesure leur impact et fournit une base objective aux budgets et aux alertes. Les pannes continuent d'arriver — l'intérêt est de réagir plus vite et de prendre des décisions mieux fondées.
- **« Plus il y a d'alertes, plus on est en sécurité. »** Les alertes déconnectées des SLO produisent surtout du bruit qui noie les signaux importants. Les alertes sur burn rate tirent précisément leur valeur de leur petit nombre et de leur pertinence.

## En résumé

Un SLO fait de la fiabilité un objectif mesurable et borné dans le temps : le SLI mesure l'expérience utilisateur, le SLO fixe le seuil de réussite, le budget d'erreur accorde une marge d'imperfection consommable, et les alertes sur burn rate ne notifient que lorsque l'impact utilisateur s'accumule réellement. Il ne remplace ni la surveillance ni le traçage : il organise ces signaux pour que livraisons, alertes et revues s'appuient sur les mêmes chiffres. Démarrer avec un ou deux services critiques, deux ou trois SLI et les données déjà issues de vos wide events et métriques est bien plus pragmatique que de concevoir d'emblée un dispositif SLO parfait pour toute l'entreprise.

Les articles suivants aborderont la propagation de contexte et l'échantillonnage, la structuration des journaux reliés aux wide events et l'exploitation du Collector en production ; la politique de budget d'erreur et la configuration concrète des alertes multi-fenêtres pourront faire l'objet d'un approfondissement dédié.

## Pour aller plus loin

- *Site Reliability Engineering: How Google Runs Production Systems*, chapitres 3, 4 et 6 (Embracing Risk, Service Level Objectives, Monitoring Distributed Systems)
- *The Site Reliability Workbook*, chapitres SLO et Alerting on SLOs (les tableaux d'origine des paramètres multi-fenêtres et multi-burn-rate)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
