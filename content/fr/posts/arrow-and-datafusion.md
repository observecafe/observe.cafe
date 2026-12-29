---
title: "Pourquoi Arrow et DataFusion forment un si bon duo"
date: 2026-12-29T13:00:00+08:00
draft: false
translationKey: arrow-and-datafusion
summary: "Une fois la couche sur disque unifiée autour de S3 et Parquet, les bases analytiques restent confrontées à deux difficultés : les conversions de format en mémoire et la réécriture d'un moteur de requêtes. Cet article détaille le rôle respectif d'Arrow et de DataFusion, explique comment un moteur utilisant Arrow comme modèle interne relie lecture, calcul, extensions et transport à faible surcoût, et précise les limites de cet assemblage."
tags: [arrow, datafusion, storage, query-engine, observability]
categories: [deep-dive]
---

## En une phrase

Apache Arrow définit un format colonnaire en mémoire et des protocoles de transport qui précisent comment organiser les données en RAM et les échanger directement entre composants ; Apache DataFusion est un moteur de requêtes embarquable écrit en Rust qui utilise Arrow comme modèle de données interne dès le départ.

L'association fonctionne bien pour deux raisons directes : DataFusion n'a pas à inventer de format mémoire propriétaire, puisque ses opérateurs et ses points d'extension échangent directement des lots Arrow ; de son côté, Arrow cesse avec DataFusion d'être une simple spécification mémoire pour disposer d'un analyseur SQL, d'un optimiseur et d'un moteur d'exécution vectorisé multithread.

## Une fois le stockage unifié, il reste deux problèmes

Dans l'article précédent, [Pourquoi les nouvelles bases analytiques choisissent S3 + Parquet](/fr/posts/s3-and-parquet/), on a vu pourquoi de nombreuses bases analytiques et backends d'observabilité délèguent la persistance au stockage objet et à Parquet. Mais écrire les fichiers ne règle que la première moitié du problème : dès qu'on veut bâtir un système réellement interrogeable, deux autres chantiers lourds apparaissent.

Le premier est le coût des conversions de format à répétition. Les bases classiques, les frameworks d'analyse et les pilotes clients ont chacun leur représentation en mémoire : les données lues depuis un fichier sont converties vers le format interne du moteur, reconverties pour passer à un plugin externe ou à Python, puis déballées ligne par ligne pour traverser JDBC ou ODBC jusqu'au client. À gros volume, une part importante du CPU part en sérialisation et en copies plutôt qu'en filtrage ou en agrégation.

Le second est la difficulté de construire un moteur de requêtes en partant de zéro. Analyse SQL, vérification de types, sélection de colonnes, poussée de prédicats, réordonnancement des jointures, ordonnancement en pipeline multithread, limites mémoire et débordement sur disque (*spill*) : chaque brique est délicate. Si chaque équipe construisant un moteur de séries temporelles, de journaux ou d'événements larges doit tout réécrire, les délais se comptent vite en années.

Arrow s'attaque au premier problème ; DataFusion au second.

## Ce que font respectivement Arrow et DataFusion

Pour comprendre pourquoi ils se complètent bien, il faut d'abord distinguer leurs périmètres.

**Apache Arrow** n'est ni une base de données ni un format de fichier sur disque. Il spécifie une disposition colonnaire des données en mémoire, dont l'unité de base est le `RecordBatch` (un ensemble de tableaux de colonnes `Array` de même longueur) :

- Les valeurs d'une même colonne sont rangées de façon contiguë en mémoire, les valeurs nulles sont marquées dans un bitmap séparé, et les chaînes de longueur variable associent un tableau d'offsets à un tampon d'octets contigu. Cette organisation exploite bien le cache processeur et permet des traitements par lots via les instructions SIMD, sans suivre des pointeurs objet par objet comme dans une disposition par lignes.
- Dès que deux composants parlent ce format, l'échange de données sur la même machine entre langages ou processus (via la C Data Interface ou la mémoire partagée) se résume à passer des pointeurs et des métadonnées, sans copie ni désérialisation.
- Sur le réseau, Arrow Flight et Flight SQL s'appuient sur gRPC pour envoyer des flux de lots Arrow directement, en évitant l'emballage et le déballage ligne par ligne propres à JDBC ou ODBC.

**Apache DataFusion**, lui, n'est pas une base autonome prête à l'emploi, mais une bibliothèque Rust de moteur de requêtes embarquable. Né dans le dépôt Apache Arrow, il est devenu un projet Apache de premier niveau en avril 2024.

Ce qui le distingue d'une base monolithique classique, c'est son architecture extensible (l'article ACM SIGMOD 2024 *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* recense plus d'une dizaine de points d'extension) :

- Via `TableProvider` et `CatalogProvider`, on expose Parquet, Iceberg, un tampon mémoire ou un stockage spécifique comme des tables logiques ;
- Via l'abstraction `ObjectStore`, le moteur accède directement au stockage objet S3 comme au disque local ;
- Via `OptimizerRule`, `PhysicalOptimizerRule` et `ExecutionPlan`, on injecte ses propres poussées d'index, élagages de partitions ou opérateurs spécialisés dans les phases d'optimisation et d'exécution ;
- Il accepte des UDF/UDAF personnalisées et permet aussi de contourner SQL en traduisant du PromQL, un langage de requête de logs ou un DSL maison en plan logique.

Rust n'imposant pas de pauses de ramasse-miettes et offrant un contrôle fin de la mémoire, le système hôte peut intégrer DataFusion directement dans son processus et concentrer ses efforts sur l'ingestion, les index et la sémantique métier.

## Pourquoi ils fonctionnent si bien ensemble

Beaucoup de moteurs savent aujourd'hui importer ou exporter du Arrow. Le lien entre DataFusion et Arrow va plus loin, sur trois points précis.

**D'abord, Arrow est le format interne de DataFusion, pas une simple couche d'adaptation en périphérie.** De nombreux moteurs plus anciens se contentent de convertir leur représentation privée en Arrow à l'entrée ou à la sortie, tout en exécutant leurs opérateurs sur leurs propres structures, ce qui rajoute une conversion. DataFusion fait circuler des `RecordBatch` d'un bout à l'autre de son pipeline (`SendableRecordBatchStream`) dès sa conception : `Filter`, `HashAggregate`, `Sort` et `Join` manipulent exactement la même structure et s'appuient directement sur les noyaux vectorisés de la bibliothèque Rust d'Arrow (`arrow-rs`).

**Ensuite, Arrow rend réellement pratique le caractère embarquable de DataFusion.** L'intérêt principal de DataFusion est de laisser le système hôte brancher ses propres sources de données, fonctions et opérateurs. Si ces interfaces d'extension exposaient des types internes au moteur, chaque nouvelle source, agrégat maison ou intégration avec Python et des services en aval demanderait du code d'adaptation. En prenant `RecordBatch` comme contrat commun, chaque point d'extension reçoit un lot colonnaire standard, et les résultats produits peuvent repartir directement via Arrow Flight ou passer à un autre langage par la C Data Interface.

**Enfin, l'écosystème Rust relie d'un seul tenant S3 + Parquet jusqu'au client.** Issu du même écosystème Arrow Rust, `parquet-rs` décode directement les blocs de colonnes en `RecordBatch`, tout en appliquant la sélection de colonnes, le filtrage par statistiques de Row Group et le saut par Page Index poussés par DataFusion. La chaîne complète ressemble à ceci :

```text
Fichiers Parquet sur stockage objet (S3)
        │  Range GET + élagage via Footer + sélection de colonnes
        ▼
  parquet-rs ──▶ décodage en Arrow RecordBatch
        │
        ▼
  Pipeline d'exécution DataFusion (Filter → HashAggregate → Sort)
        │  échange de RecordBatch entre opérateurs, noyaux vectorisés arrow-rs
        ▼
  Arrow Flight / Flight SQL / C Data Interface
        │
        ▼
  Tableaux de bord / BI / Python / services appelants
```

En réunissant cet article et le précédent, le découpage en couches courant des bases analytiques récentes prend la forme suivante :

| Couche | Composants standards courants | Rôle principal |
|---|---|---|
| Stockage persistant | Stockage objet (protocole S3) | Faible coût, haute durabilité, découplage stockage/calcul |
| Format de fichier sur disque | Apache Parquet | Sélection de colonnes, forte compression, élagage par statistiques |
| Format de table et métadonnées | Apache Iceberg / Manifeste | Isolation par instantanés, évolution de partitionnement, commits atomiques |
| Mémoire et transport | Apache Arrow / Arrow Flight | Disposition colonnaire en mémoire, échange inter-composants, transfert réseau par lots |
| Planification et exécution | Apache DataFusion | Optimiseur, exécution parallèle multithread, extensions modulaires |

Là où construire une base obligeait autrefois à tout écrire du bloc disque jusqu'au pilote client, chaque couche dispose désormais de composants ouverts qui évoluent indépendamment ; une équipe peut se concentrer sur la couche qui compte vraiment pour son cas d'usage.

## En observabilité : un exemple concret

Reprenons le service de paiement de l'article [Pourquoi les nouvelles bases analytiques choisissent S3 + Parquet](/fr/posts/s3-and-parquet/).

La chaîne de paiement produit en continu des [événements larges](/fr/posts/wide-events/) via [OpenTelemetry](/fr/posts/open-telemetry/), dont l'historique est déjà stocké en lots Parquet dans le stockage objet. En investigation, il faut toutefois combiner deux choses : remonter 25 jours en arrière dans l'historique, et consulter immédiatement les données chaudes arrivées dans les 10 dernières secondes qui ne sont pas encore écrites en Parquet, tout en calculant des percentiles de latence et des taux d'erreur par `payment.channel` et `service.version`.

Avec Arrow + DataFusion pour la couche de requête, le montage ressemble à ceci :

1. Les nœuds d'ingestion n'exposent pas les événements un par un aux requêtes : sur une courte fenêtre (quelques centaines de millisecondes ou quelques milliers de lignes), ils les regroupent en mémoire dans de petits `RecordBatch` Arrow placés dans un tampon chaud.
2. L'équipe implémente un `TableProvider` sur mesure qui rassemble sous une même table logique les lots présents dans le tampon mémoire chaud et les fichiers Parquet historiques correspondants sur S3.
3. Quand un ingénieur suit la démarche décrite dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/) et filtre sur `service.version = '2.4.1'` et `http.response.status_code = 502` en ne demandant que `timestamp`, `tenant.id`, `downstream.duration.ms` et `error.type`, DataFusion pousse automatiquement la plage horaire, les filtres et la sélection de colonnes vers les deux sources, chaude et froide.
4. Les fichiers historiques sont lus par `Range GET` après saut des Row Groups hors sujet puis décodés en `RecordBatch`, tandis que le tampon chaud fournit directement ses `RecordBatch` en mémoire. Les deux flux convergent dans le même opérateur d'agrégation multithread, et le résultat repart via Arrow Flight vers le tableau de bord ou un script d'investigation.

Inutile de maintenir deux chemins de requête séparés pour les deux sources, ni de réécrire un optimiseur SQL ou un agrégateur de percentiles.

## Les limites concrètes en production

S'épargner l'écriture d'un moteur d'exécution ne veut pas dire qu'intégrer DataFusion règle tout. En pratique, quatre points restent à la charge du système hôte :

- **Il gère l'exécution des requêtes, pas le stockage ni l'ordonnancement distribué**. DataFusion est un moteur de requêtes multithread sur un nœud. Le WAL d'écriture, la compaction des petits fichiers, le découpage et la tolérance aux pannes entre plusieurs nœuds, les droits d'accès et l'isolation multi-locataires doivent être développés par le système hôte ou fournis par d'autres briques.
- **Les agrégations à haute cardinalité peuvent saturer la mémoire**. En observabilité, un `GROUP BY` ou un `Join` sur `user.id` ou `trace_id` fait grimper la RAM très vite. Avant la mise en production, il faut configurer une limite de pool mémoire (`MemoryPool`), choisir une taille de lot adaptée et tester le chemin de débordement sur disque (*spill-to-disk*) afin qu'une requête trop large ne fasse pas tomber le nœud en OOM.
- **Les lots trop petits et les schémas larges instables freinent l'exécution**. Le calcul vectorisé repose sur des tableaux contigus de quelques milliers de lignes au schéma stable. Si le tampon chaud découpe des lots de quelques dizaines de lignes seulement, ou si les événements larges font apparaître en permanence des centaines de colonnes creuses et dynamiques, la fusion de lots et l'alignement de schéma deviennent vite le nouveau goulet CPU.
- **Les extensions profondes ont un coût de maintenance lors des montées de version**. Tant qu'on reste sur l'API SQL ou DataFrame de haut niveau, les mises à jour restent simples. Si le projet implémente de nombreux traits internes (opérateurs physiques et règles d'optimisation maison), le rythme rapide d'évolution de DataFusion impose de prévoir du temps de refonte et de tests de non-régression à chaque version majeure.

## Quelques idées reçues

- **« Il suffit de choisir entre Arrow et Parquet »**. Ils interviennent à deux étapes différentes : Parquet sert au stockage sur disque, avec pour priorité la compression et le saut de blocs ; Arrow sert au calcul en mémoire, avec une disposition contiguë à faible coût d'accès. En pratique, on stocke en Parquet et on lit en mémoire sous forme Arrow.
- **« Utiliser Arrow garantit du zéro-copie de bout en bout »**. Le zéro-copie évite surtout les conversions de format et les copies complètes lors des passages entre composants ou langages. La décompression et le décodage depuis Parquet, la reconstruction de tableaux compacts après un filtre ou l'envoi d'octets sur le réseau impliquent toujours allocations et copies ; l'optimisation passe encore par un vrai profilage.
- **« Sans Rust, impossible d'utiliser DataFusion »**. La bibliothèque cœur est en Rust, mais il existe des bindings Python officiels ; on peut aussi encapsuler le moteur dans un service Arrow Flight SQL interrogé depuis d'autres langages, ou échanger des lots dans le même processus via la C Data Interface.
- **« Passer à Arrow + DataFusion accélère automatiquement les requêtes d'un ordre de grandeur »**. Sur des scans colonnaires et des agrégations de plusieurs millions de lignes, le gain est net. En revanche, si la lenteur vient d'un stockage objet encombré de petits fichiers, d'un mauvais partitionnement, de l'absence d'index ou d'une charge OLTP faite de lectures et mises à jour ponctuelles à la milliseconde, changer de moteur d'exécution ne résoudra pas le problème.

## Résumé

Arrow et DataFusion forment un bon duo non par effet de mode, mais parce que leurs rôles s'emboîtent proprement : Arrow élimine les coûts de conversion entre composants grâce à un format colonnaire unifié en mémoire et sur le réseau, et DataFusion s'appuie directement dessus pour offrir un optimiseur et une exécution vectorisée multithread sous forme de bibliothèque Rust embarquable. Placés au-dessus de S3 et Parquet, le stockage, le format de fichier, le format de table, la mémoire et l'exécution ont chacun leur périmètre, ce qui évite de tout réécrire pour bâtir une base analytique ou un backend d'observabilité. Il faut toutefois garder des attentes réalistes : ce couple règle l'exécution des requêtes, mais la fiabilité de l'ingestion, la compaction des petits fichiers et la maîtrise mémoire sur haute cardinalité restent le travail du système hôte.

## Pour aller plus loin

- [Documentation officielle Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentation officielle Apache Arrow — Arrow Flight RPC](https://arrow.apache.org/docs/format/Flight.html)
- [Documentation officielle Apache Arrow — Arrow Flight SQL](https://arrow.apache.org/docs/format/FlightSql.html)
- [Documentation officielle Apache DataFusion — Introduction & User Guide](https://datafusion.apache.org/user-guide/introduction.html)
- Andrew Lamb et al., *Apache Arrow DataFusion: A Fast, Embeddable, Modular Analytic Query Engine* (ACM SIGMOD 2024)
