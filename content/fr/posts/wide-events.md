---
title: "Que sont les wide events (événements larges)"
date: 2026-12-26T11:00:00+08:00
draft: false
translationKey: wide-events
summary: "Un wide event (événement large) est un enregistrement structuré unique portant autant de dimensions que possible sur une unité de travail, en préservant les champs à haute cardinalité et en reportant l'agrégation au moment de la requête. Cet article explique pourquoi les wide events sont apparus, leurs origines, leur lien avec les métriques, les journaux et les traces, et comment les mettre en œuvre avec OpenTelemetry."
tags: [wide-events, observability, structured-logging, tracing]
categories: [deep-dive]
---

## En une phrase

Un wide event (événement large) est un enregistrement structuré unique, aussi riche en champs que raisonnablement utile. Lorsqu'une requête, une tâche d'arrière-plan ou un message se termine, on consigne dans un même enregistrement tout ce qui peut compter pendant une investigation — l'émetteur, la route empruntée, la version, la durée de chaque appel en aval, le résultat et les attributs métier — et l'on laisse l'agrégation et le découpage au moment de la requête.

« Large » renvoie au nombre de champs et de dimensions, pas à une ligne de journal interminable. L'idée est de condenser la vue complète d'une requête en une ligne interrogeable, plutôt que d'avoir à la reconstituer après coup à partir d'une douzaine de lignes dispersées.

## Partir du problème de l'assemblage de journaux

Reprenons le service de paiement. Une requête de paiement traverse la passerelle, l'authentification, les commandes, le canal de paiement, le cache et la base de données. Les journaux ressemblent habituellement à ceci :

```text
10:00:01 auth ok user=u_88421
10:00:01 cache miss key=cart:9921
10:00:01 db query orders 12ms
10:00:02 channel timeout order=o_5561
10:00:02 request failed status=502
```

Chaque ligne consigne un fait local : pour déboguer, il faut tout réassembler à coup de trace ID, de fenêtres temporelles et d'identifiants de commande. Les journaux s'accumulent, mais dès que l'on demande « parmi les requêtes en échec récentes, combien proviennent de la nouvelle version, d'un canal précis ou d'un tenant particulier ? », ces champs sont éparpillés sur des lignes différentes et ne se corrèlent qu'à grand renfort de `grep` et de recoupements manuels.

Les métriques représentent l'extrême inverse. Pour rester économiques et rapides, elles sont pré-agrégées à l'écriture en valeurs numériques accompagnées de quelques étiquettes à faible cardinalité comme le service et le code de statut. Elles signalent que le taux d'échec augmente, mais ne permettent pas de découper par `user_id` ou `order_id` : la combinatoire de ces valeurs est quasi infinie et ferait exploser le nombre de séries temporelles si on les utilisait comme étiquettes.

Les wide events comblent cet espace : ils n'éparpillent pas le contexte comme des journaux étroits, et ils n'effacent pas le détail par pré-agrégation comme les métriques.

## À quoi ressemble un wide event

Voici un wide event simplifié émis à la fin d'une requête de paiement :

```json
{
  "timestamp": "2026-12-26T02:15:30.120Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "service.name": "payment",
  "service.version": "2.4.1",
  "deployment.environment": "prod",
  "http.method": "POST",
  "http.route": "/v1/payments",
  "http.response.status_code": 502,
  "user.id": "u_88421",
  "tenant.id": "t_7f3",
  "region": "cn-east-1",
  "order.id": "o_5561",
  "payment.channel": "acme",
  "order.amount": 199.0,
  "currency": "CNY",
  "feature.flag.routing": "v2",
  "duration.ms": 412,
  "db.duration.ms": 12,
  "cache.duration.ms": 3,
  "downstream.duration.ms": 380,
  "error.type": "channel_timeout"
}
```

Plusieurs points ressortent immédiatement :

- **La granularité est l'unité de travail.** Cet événement correspond à une requête `POST /v1/payments` ; les tâches d'arrière-plan, webhooks et consommations de files suivent le même principe.
- **Les champs sont des dimensions.** Les valeurs à haute cardinalité comme `user.id` et `order.id` sont conservées directement, sans fusion préalable.
- **Tout est structuré et interrogeable.** Chaque champ possède un nom et un type ; inutile de découper du texte à l'aide d'expressions régulières.
- **Les durées et l'issue figurent au même endroit.** Durée totale, durées par segment, code de statut et type d'erreur sont visibles d'un seul coup d'œil.

En pratique, on privilégie souvent une structure plate `clé: valeur`, sans imbrication. Les attributs OpenTelemetry sont eux aussi des paires clé-valeur plates, avec un regroupement sémantique par préfixes comme `http.*` et `db.*`.

## Pourquoi « large » fonctionne : haute cardinalité et agrégation à la lecture

Les wide events tiennent leur efficacité de deux mécanismes.

Le premier consiste à préserver les dimensions à haute cardinalité. La cardinalité mesure le nombre de valeurs distinctes que peut prendre une dimension. `payment.channel` n'a peut-être qu'une douzaine de valeurs (faible cardinalité, adaptée aux étiquettes de métriques) ; `user.id`, `order.id` et `trace_id` sont presque uniques pour chaque requête (haute cardinalité). Par souci d'efficacité, les systèmes de métriques se limitent généralement aux étiquettes à faible cardinalité, alors que les wide events sont des enregistrements bruts dans une base orientée colonnes sur lesquels on peut appliquer un `GROUP BY` sur n'importe quel champ — même ceux à cardinalité extrême comme un identifiant utilisateur.

Le second consiste à reporter l'agrégation au moment de la requête. Les métriques agrègent à l'écriture : chaque requête alimente un compteur ou un histogramme à son arrivée, et le détail est perdu en chemin. Les wide events agrègent à la lecture : les événements bruts sont conservés et le moteur de requête calcule à la demande taux de succès, latence p95 et répartition des erreurs. Chaque requête mobilise davantage de calcul, mais n'importe quel découpage imprévu reste possible.

On retrouve exactement le principe de [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/) : la surveillance répond à « le système est-il en bonne santé ? », tandis que l'observabilité doit expliquer « pourquoi en est-il arrivé là ? ». Les wide events traduisent la capacité à « recouper n'importe quelle combinaison de dimensions » en choix de modèle de données : conserver d'abord des données complètes, poser les questions ensuite.

Une formulation souvent citée en pratique résume bien cette approche : les données sont stockées sous forme d'événements de journaux structurés arbitrairement larges (souvent appelés « canonical logs » ou « service logs »), généralement accompagnés des identifiants de trace et de span. Ces événements peuvent être visualisés dans le temps sous forme de trace, isolés jusqu'à un événement unique ou observés de haut ; on les explore par `GROUP BY` et ventilations. L'agrégation s'effectue à la lecture, les événements bruts restent disponibles pour les requêtes ad hoc, et métriques, journaux et traces peuvent tous dériver du même jeu de données.

## Un seul jeu de données, trois vues

Les wide events ne fusionnent pas métriques, journaux et traces en un seul système monolithique. Ils montrent plutôt que ces trois signaux peuvent être **trois vues différentes d'un même jeu d'événements** :

- ordonnés dans le temps et reliés par `trace_id`, les événements forment une trace distribuée ;
- agréger `duration.ms` et `http.response.status_code` à la lecture produit des métriques, comme le taux de succès ou les percentiles de latence ;
- consulter l'ensemble des champs d'un événement unique équivaut à une ligne de journal structuré.

Mieux vaut voir les « trois piliers » comme trois façons d'exploiter les données plutôt que comme trois stockages nécessairement séparés. L'idée n'est pas neuve : dès 2019, la conférence USENIX LISA *Wide Event Analytics* qualifiait l'opposition entre traces et événements de « fausse dichotomie » — un Span est lui-même un événement doté d'attributs, et des wide events peuvent tout aussi bien dériver de traces.

## D'où vient cette approche

Les wide events ne sont pas une invention récente ; leur filiation est assez nette.

Vers 2019, des équipes ont commencé à émettre une unique ligne de journal très dense à la fin de chaque requête, en parallèle des journaux habituels dispersés, pour résumer ses caractéristiques clés. La pratique s'est étendue à toutes sortes de services — API externes, chaque webhook, tokenisation dans des coffres sensibles, chargements de pages de tableau de bord. On s'est vite aperçu que regrouper l'information sur une seule ligne dense rendait les requêtes et les agrégations plus simples à écrire et plus rapides à exécuter. C'était déjà presque l'idée des wide events, exprimée à l'époque sous forme de « ligne de journal ».

Avec la maturité de l'analyse à haute cardinalité et du traçage distribué, l'approche a été systématisée et s'est imposée comme format central dans les réflexions autour de l'« Observabilité 2.0 » : conserver autant de dimensions que possible dans un événement et en dériver tout le reste. Les moteurs orientés colonnes et les backends de traces ont suivi, puisqu'un Span racine riche en attributs constitue naturellement un wide event.

L'embryon était donc « une ligne de journal agrégée » ; à mesure que les moteurs de requête et le traçage ont mûri, elle s'est muée en un modèle d'événement complet et interrogeable dont découlent les autres vues.

## Le lien avec OpenTelemetry

Les wide events traitent du modèle de données et de la conception des champs ; [OpenTelemetry](/fr/posts/open-telemetry/) traite de la collecte, du transport et des standards de nommage. Les deux se complètent sans se concurrencer.

Dans l'écosystème OTel, les wide events disposent de deux supports naturels :

- **Un Span racine (ou un Span marqué comme principal).** Le Span racine d'une requête porte tous les attributs standard (`http.*`, `db.*`) ainsi que les attributs métier : il est en soi un wide event. Le guide communautaire *A Practitioner's Guide to Wide Events* recommande d'ajouter un attribut conventionnel `main=true` au Span qui englobe une requête complète ; une simple requête `SELECT count(*) ... WHERE main = true GROUP BY http.route` révèle alors le profil de trafic de chaque service.
- **Un LogRecord.** Un journal structuré émis à la fin d'une requête fait tout aussi bien office de wide event, et se montre particulièrement adapté aux tâches d'arrière-plan et aux messages asynchrones dépourvus de contexte de requête complet.

Les conventions sémantiques d'OTel garantissent un nommage cohérent — `service.name`, `http.route`, `db.system`, etc. — afin qu'un service A n'appelle pas un champ `user_id` tandis qu'un service B le nomme `uid`. OTLP et le Collector assurent un acheminement fiable. Mais OTel fournit le tuyau et le vocabulaire : **le choix des champs à y placer reste entièrement votre décision de conception**.

## Un exemple concret

Revenons à l'incident d'augmentation des échecs de paiement.

Avec des wide events, le service de paiement n'émet plus une douzaine de lignes de journaux dispersées. Il produit un événement complet en fin de requête, ou regroupe ses attributs sur le Span racine. L'investigation se déroule ainsi :

1. On agrège les événements par `service.version` et `payment.channel`, ce qui révèle une concentration des échecs sur la version `2.4.1` et le canal `acme`.
2. On regroupe par `http.response.status_code` pour confirmer qu'il s'agit de 502 et non de 4xx.
3. On ouvre quelques événements en erreur : `downstream.duration.ms` atteint 380 ms et `error.type = channel_timeout`, ce qui pointe vers un dépassement de délai du canal en aval.
4. Pour inspecter la chaîne d'appels, on suit `trace_id` jusqu'à la Trace correspondante et l'on examine le Span enfant sur le saut vers le canal de paiement.
5. Pour mesurer l'impact sur un tenant donné, on filtre directement par `tenant.id` et `user.id` — ces dimensions à haute cardinalité étaient présentes dès l'origine, sans ajout d'instrumentation ni redéploiement.

Ces mêmes événements permettent d'agréger directement le taux de succès et la latence p95, voire d'alimenter les SLO. Le gain est concret : l'information nécessaire à l'enquête est capturée dès la collecte, au lieu d'être ajoutée dans l'urgence pendant un incident.

## Avantages et bénéfices

Appliqués au quotidien en ingénierie, les wide events apportent plusieurs bénéfices majeurs :

- **Les questions imprévues restent solvables.** Comme les événements bruts et les dimensions à haute cardinalité sont conservés, on peut croiser n'importe quelle combinaison de dimensions en plein incident sans instrumenter ni redéployer. C'est la différence de fond avec les métriques pré-agrégées.
- **Le contexte est rassemblé, sans assemblage manuel.** Point d'entrée, appels en aval, durées, résultat et attributs métier cohabitent dans un même enregistrement, évitant de recaler une dizaine de journaux étroits par trace ID et horodatage ; les investigations sont plus courtes.
- **Les trois signaux restent cohérents.** Métriques, journaux et traces dérivant des mêmes événements, on élimine le syndrome « les métriques disent A, les journaux disent B et aucune trace ne correspond » ; chronologies et statistiques concordent par construction.
- **Des requêtes plus simples, des agrégations plus rapides.** L'information est condensée sur une ligne et les noms de champs servent directement de dimensions ; sur un stockage orienté colonnes, les `GROUP BY` et agrégations sont plus courts à écrire et plus rapides à exécuter.
- **La corrélation est native.** `trace_id`, `span_id` et `request_id` sont de simples champs : les événements peuvent être agrégés indépendamment tout en donnant un accès direct à la Trace complète, sans couture entre événements et traçage.
- **Un seul jeu de données, des coûts plus faciles à maîtriser.** On ne collecte plus et ne stocke plus le même fait en triple pour les métriques, les journaux et les traces, ce qui réduit les écritures et la rétention redondantes ; combiné à un échantillonnage par événement (conserver toutes les erreurs, échantillonner le trafic normal), le coût s'estime par unité de travail.
- **Les SLO et l'analyse métier réutilisent la même source.** Taux de succès, latence et budgets d'erreur s'agrègent directement depuis les événements, sans rapport parallèle susceptible de diverger de la surveillance ; les mêmes données s'analysent aussi par canal, tenant ou version — une couche analytique sur les données système.

Ces bénéfices supposent une condition préalable : concevoir les champs avec soin et accompagner le tout de politiques d'échantillonnage et de rétention adaptées. Les wide events réduisent la complexité des requêtes et de la corrélation ; ils ne réduisent pas automatiquement le coût de collecte — c'est le sujet de la mise en œuvre ci-dessous.

## Comment le mettre en œuvre

**1. Caler la granularité sur l'unité de travail.** Une requête, une tâche planifiée ou un message consommé correspond à un wide event. Évitez de morceler une même requête en plusieurs événements sans lien, sous peine de retomber dans l'assemblage manuel.

**2. Agréger en fin de traitement.** Accumulez les attributs dans un objet de contexte lié à la requête et émettez une seule fois au retour de la réponse (ou à la fin du job). Les détails intermédiaires peuvent rester dans des Spans enfants ou des journaux de débogage, mais il doit exister un « événement principal » par unité.

**3. Concevoir les champs à partir des questions d'investigation.** Partez des axes sur lesquels vous aurez besoin de filtrer et de regrouper, puis dressez la liste : service et version, environnement et région, route et statut, identifiants à haute cardinalité (utilisateur, tenant), dimensions métier (canal, montant, feature flags), ventilation des durées et type d'erreur. Suivez les conventions sémantiques OTel pour les champs standard et adoptez un préfixe cohérent pour les attributs métier.

**4. Adopter une convention de Span principal / événement principal.** Veillez à ce que chaque service n'ait qu'un seul événement ou Span marquant l'unité de travail complète ; sinon, la multitude de Spans enfants fausse les statistiques de trafic et complique l'écriture des requêtes.

**5. Planifier l'échantillonnage et les coûts dès le départ.** Chaque wide event est volumineux et tout conserver à 100 % coûte cher. Une pratique répandue combine un échantillonnage en tête (head sampling) comme socle, un échantillonnage en queue (tail sampling) pour conserver les erreurs et les requêtes lentes (garder près de 100 % des erreurs), l'envoi par lots via le Collector, et l'indexation réservée aux champs les plus sollicités. Ne conservez pas tout le détail haute cardinalité indéfiniment : appliquez une rétention par paliers.

**6. Ne pas supprimer les métriques.** Pour des indicateurs stables, à haute fréquence et faible cardinalité comme le CPU, la longueur de file ou le débit par route fixe, la pré-agrégation reste moins coûteuse et plus rapide ; les wide events prennent en charge les enquêtes complexes, imprévues et à haute cardinalité. Les deux coexistent.

## Idées reçues courantes

- **« Un wide event est juste une très longue ligne de journal. »** Ce qui compte, ce sont les champs structurés, les dimensions à haute cardinalité et la capacité de requête, pas la longueur. Concaténer du texte sur une ligne sans noms de champs ne permet toujours pas de faire un `GROUP BY`.
- **« Les wide events remplacent les métriques, les journaux et les traces. »** Ils unifient la forme de stockage et la manière d'interroger, pas les deux autres vues. Les métriques pré-agrégées gardent l'avantage en coût et en latence, et la structure chronologique des Traces reste irremplaçable ; la formulation juste est « un jeu de données, trois vues dérivées ».
- **« Plus c'est large, mieux c'est : autant tout y mettre. »** Plus de champs signifie plus de coûts d'ingestion, de stockage et de requête, ainsi que davantage de bruit. Concevez le schéma autour des besoins d'enquête ; les détails déjà accessibles via les Spans enfants grâce à `trace_id` n'ont pas besoin d'être dupliqués. La largeur a des limites.
- **« Intégrer OpenTelemetry donne automatiquement des wide events. »** OTel fournit le support, le protocole et les conventions de nommage ; il ne choisit pas les champs à votre place. Les dimensions métier, l'agrégation au niveau de la requête, le marquage du Span principal et l'échantillonnage restent à concevoir.
- **« Les wide events ne concernent que les requêtes HTTP. »** Les tâches d'arrière-plan, webhooks, consommations de messages et traitements par lots sont eux aussi des unités de travail ; sans contexte HTTP, utilisez un LogRecord ou un événement dédié avec des champs comme le nom du job et l'identifiant de lot.
- **« Les wide events rendent les journaux ordinaires inutiles. »** Non. Les journaux de débogage fins et ceux des bibliothèques tierces restent précieux ; les wide events forment la colonne vertébrale et l'index, tandis que les journaux détaillés servent à approfondir un point précis.

## En résumé

Les wide events rassemblent le contexte d'investigation d'une unité de travail dans un enregistrement structuré à haute cardinalité, conservent les données brutes et reportent l'agrégation au moment de la requête, permettant de recouper n'importe quelle combinaison de dimensions ; métriques, journaux et traces peuvent tous dériver de ce même jeu de données. Héritiers des lignes de journaux canoniques, ils disposent aujourd'hui d'un support standardisé avec OpenTelemetry, mais la conception des champs, l'échantillonnage et la maîtrise des coûts restent un vrai travail d'ingénierie. La largeur n'est pas une fin en soi : l'objectif est de pouvoir poser n'importe quelle question après coup.

Les articles suivants prolongeront cette réflexion : fonctionnement de la propagation de contexte et de la corrélation de traces, choix des stratégies d'échantillonnage, structuration des journaux et articulation avec les wide events, et exploitation du Collector en production.

## Pour aller plus loin

- [A Practitioner's Guide to Wide Events (la convention du Span principal)](https://cleskowsky.github.io/assets/papers_we_love/a_practitioners_guide_to_wide_events.pdf)
- [USENIX LISA 2019 — Wide Event Analytics](https://www.usenix.org/sites/default/files/conference/protected-files/lisa19_slides_wiedler.pdf)
