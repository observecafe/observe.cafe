---
title: "Pourquoi les nouvelles bases analytiques choisissent S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "De nombreuses bases analytiques, moteurs de séries temporelles et backends d'observabilité récents choisissent le stockage objet (protocole S3) associé à Apache Parquet. Cet article explique les trois limites des couches de stockage maison, ce qu'apportent S3 et Parquet, les chemins de lecture et d'écriture des moteurs orientés stockage objet, ainsi que leurs limites sur la latence, les petits fichiers et les recherches ponctuelles."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## En une phrase

Beaucoup de bases de données analytiques récentes, de moteurs de séries temporelles et de backends de journaux, de traces et d'événements larges reposent sur le stockage objet (protocole S3) associé à Apache Parquet. La raison est simple : les deux pièces les plus coûteuses et les plus difficiles à maintenir d'une base — le stockage persistant et le format de fichier sur disque — disposent déjà de standards matures. Les reprendre tels quels permet de concentrer l'effort d'ingénierie sur la mise en tampon d'écriture, l'indexation, le cache et le moteur de requêtes.

Les données sont ainsi stockées directement dans un stockage objet peu coûteux et élastique, les nœuds de calcul deviennent une couche d'exécution sans état, et les fichiers ne restent plus liés à une seule base de données.

## Pourquoi le stockage maison atteint vite ses limites

Historiquement, construire une base distribuée d'analyse ou d'observabilité revenait à gérer soi-même la couche de stockage : attacher des SSD locaux ou des disques blocs cloud à chaque nœud, écrire le partitionnement, la réplication et la reprise sur panne, puis définir un format de fichier binaire privé.

À petite échelle, cette approche tourne sans encombre. Dès que l'on passe au téraoctet ou au pétaoctet, trois problèmes ressortent :

- **Stockage et calcul sont liés, et le coût suit les données froides**. Passer la rétention de 7 jours à 90 jours consiste rarement à ajouter quelques disques : il faut souvent agrandir des groupes entiers de nœuds avec CPU et mémoire, et payer beaucoup de calcul pour héberger un historique rarement interrogé.
- **La charge d'exploitation pèse lourd**. Une panne de nœud oblige à reconstruire des réplicas, un redimensionnement déplace plusieurs téraoctets de partitions, et la réplication inter-zones consomme de la bande passante tout en exposant au split-brain. Les équipes passent souvent plus de temps à garder les données intactes sur disque qu'à travailler sur le moteur de requêtes.
- **Les données restent enfermées dans un format propriétaire**. Une fois écrites dans les fichiers internes d'un moteur, ni les autres outils d'analyse, ni les traitements par lots hors ligne, ni les scripts d'audit ne peuvent les lire directement ; il faut mettre en place des pipelines d'exportation et conserver une seconde copie.

En observabilité, ce décalage est particulièrement marqué. Les journaux, les traces et les [événements larges](/fr/posts/wide-events/) représentent un volume d'écriture élevé avec des dizaines ou centaines de champs par enregistrement. La plupart ne seront plus jamais rouverts après ingestion, mais en cas d'incident ou lors d'un bilan mensuel de [SLO](/fr/posts/service-level-objectives/), il faut pouvoir filtrer en quelques secondes sur n'importe quelle dimension à haute cardinalité. Garder plusieurs dizaines de jours d'historique sur un cluster à disques locaux fait vite monter la facture.

## Pourquoi S3 (stockage objet)

On ne choisit pas le stockage objet parce qu'il est rapide. Au contraire, la latence d'une requête isolée se situe autour de quelques dizaines de millisecondes, les fichiers ne peuvent pas être modifiés sur place et il n'y a pas de sémantique POSIX. On le choisit pour trois propriétés plus fondamentales :

**1. Peu coûteux et durable par défaut.** On paie au volume réellement stocké sans réserver de disques vides pour les pics, pour un coût mensuel au Go qui représente souvent une fraction — jusqu'au dixième — du stockage bloc cloud. L'encodage d'effacement inter-zones, la réplication et le remplacement des disques défectueux sont gérés par l'infrastructure sous-jacente, ce qui évite à la base de réécrire la partie la plus délicate de la réplication distribuée et du rééquilibrage.

**2. Un calcul vraiment sans état.** Tant que l'unique source de vérité réside dans le stockage objet, les nœuds de calcul n'ont plus à porter plusieurs téraoctets d'état. Lors d'un pic de requêtes, on peut démarrer rapidement un lot de nœuds pour lire en parallèle, puis réduire la flotte en période calme ; si une machine tombe, on la remplace directement sans attendre des heures de reconstruction de réplicas.

**3. Un débit élevé derrière une interface standard.** Dire que le stockage objet est « lent » revient souvent à confondre latence unitaire et débit agrégé. Les réseaux cloud actuels atteignent couramment plusieurs dizaines à une centaine de Gbps. L'article VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* a montré qu'avec des lectures par plages de grande taille fortement parallélisées, un moteur analytique lisant directement le stockage objet approche le débit d'un entrepôt équipé de caches SSD locaux. De plus, l'API S3 est devenue un standard commun au cloud public, au cloud privé et aux déploiements sur site : coder contre `PUT`, `GET` et `Range GET` suffit pour tourner dans la plupart des environnements.

## Pourquoi Parquet

Le stockage objet seul ne suffit pas. Déposer du JSON brut ou des journaux texte dans S3 réduit bien le coût de stockage, mais chaque requête oblige à télécharger des fichiers entiers et à les analyser ligne par ligne, ce qui sature vite le réseau et le CPU.

Apache Parquet répond à un problème précis : lire le moins d'octets possible sur un stockage à latence élevée et calculer vite sur ce qui est lu. Un fichier Parquet s'organise schématiquement ainsi :

```text
+-------------------------------------------------------+
| Magic Number ("PAR1")                                 |
+-------------------------------------------------------+
| Row Group 1                                           |
|   ├── Column A Chunk (Page 1, Page 2, ...)            |
|   ├── Column B Chunk (Page 1, Page 2, ...)            |
|   └── Column C Chunk (Page 1, Page 2, ...)            |
+-------------------------------------------------------+
| Row Group 2                                           |
|   ├── Column A Chunk ...                              |
|   └── ...                                             |
+-------------------------------------------------------+
| Footer Metadata                                       |
|   ├── Définition du schéma                            |
|   ├── Offsets en octets par Row Group / Column Chunk  |
|   └── Statistiques (Min / Max / Nulls) + Bloom Filter |
+-------------------------------------------------------+
| Footer Length (4 bytes) | Magic Number ("PAR1")       |
+-------------------------------------------------------+
```

Cette organisation apporte quatre gains directs sur stockage objet :

- **Sélection de colonnes combinée à HTTP `Range GET`**. Une requête analytique ne touche souvent que trois ou quatre champs sur quatre-vingts (horodatage, code de statut, canal, latence). Le moteur lit d'abord le Footer en fin de fichier pour obtenir les offsets des colonnes voulues, puis ne télécharge que ces plages via `Range GET`, sans jamais transférer les autres colonnes. Sur des [événements larges](/fr/posts/wide-events/) riches en attributs, l'économie réseau est immédiate.
- **Forte compression, qui réduit à la fois le stockage et les octets lus**. Dans une même colonne, les valeurs partagent le même type et se répètent localement. L'encodage par dictionnaire (Dictionary), par plages (RLE) ou différentiel (Delta), combiné à Zstd ou Snappy, ramène couramment des événements structurés à environ un dixième de la taille du JSON brut.
- **Élagage de blocs par statistiques (Predicate Pushdown)**. Le Footer et le Page Index stockent le minimum, le maximum et le nombre de valeurs nulles de chaque Row Group et de chaque Page, avec éventuellement des filtres de Bloom. Sur un filtre par plage horaire, code de statut ou nom de service, la lecture du Footer suffit à ignorer la majorité des blocs hors sujet.
- **Format ouvert adapté au calcul vectorisé**. Une fois décodées, les données colonnaires alimentent directement un format colonnaire en mémoire (comme Apache Arrow) pour être agrégées par lots avec les instructions SIMD du CPU, sans reconstruire d'objets ligne par ligne. Le format étant public, d'autres moteurs ou traitements hors ligne peuvent lire les mêmes fichiers sans passer par un système unique.

## Les quatre couches qui en font une vraie base

S3 assure la persistance de gros objets immuables et Parquet fournit le format colonnaire sur disque, mais les deux ensemble ne constituent pas encore une base de données : ils ne règlent ni l'écriture en continu, ni la prolifération des petits fichiers, ni la cohérence transactionnelle multi-fichiers, ni la latence sur données chaudes. Les architectures modernes orientées stockage objet (*Object-Storage-First*, parfois appelées *Zero-Disk*) ajoutent généralement quatre couches par-dessus :

```text
Flux d'écriture (OTLP / SQL / Batch)
        │
        ▼
  Nœuds d'ingestion (tampon mémoire + WAL sur disque/objet)
        │  Mise en lots, encodage colonnaire, tri, PUT périodique
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │               Stockage objet (protocole S3)              │
  │     Fichiers Parquet immuables + Manifeste (Manifest)    │
  └───────────────┬──────────────────────────────────┬───────┘
                  │ Compaction en arrière-plan       │ Range GET (par colonne/bloc)
                  ▼                                  ▼
    Fusion petits fichiers / purge        Nœuds sans état (+ cache NVMe/RAM lecture seule)
```

1. **Tampon d'écriture et WAL** : Les nouvelles données ne sont pas envoyées enregistrement par enregistrement vers S3. Les nœuds d'ingestion les regroupent en mémoire par fenêtre de temps ou par partition, tout en écrivant un journal de pré-écriture (WAL — de plus en plus souvent écrit lui-même par petits lots sur un stockage objet à faible latence ou une couche de journalisation légère) pour éviter toute perte. Une fois un seuil de taille ou de durée atteint, le lot est encodé en Parquet et envoyé en un seul `PUT`.
2. **Compaction en arrière-plan** : Des vidages fréquents produisent de nombreux petits fichiers Parquet, ce qui ralentit les lectures et gonfle les coûts d'API. Des tâches de fond fusionnent ces petits fichiers en fichiers de quelques dizaines à quelques centaines de mégaoctets, retriés selon le temps, le nom de service ou d'autres dimensions fréquentes afin d'améliorer l'élagage Min/Max, tout en supprimant les données expirées.
3. **Manifeste de métadonnées et instantanés (Manifest / Catalog)** : Le stockage objet n'offre pas de transactions sur plusieurs fichiers. La base maintient donc un manifeste — ou utilise directement un format de table ouvert comme Apache Iceberg — qui recense les fichiers Parquet valides d'un instantané et les plages couvertes. Une fois les fichiers écrits, le manifeste est mis à jour atomiquement afin que chaque lecture voie un état cohérent.
4. **Le disque local réduit à un cache en lecture seule** : Les nœuds de requête conservent des SSD NVMe locaux et de la mémoire pour mettre en cache les blocs chauds et les Footers, mais le disque local ne porte plus l'unique copie des données. En cas de succès en cache, la réponse tombe sous la seconde ; si un nœud redémarre ou est remplacé, il recharge simplement depuis S3, ce qui allège nettement l'exploitation.

Comparaison des deux approches :

| Dimension | Architecture classique sur disque local / bloc | Architecture découplée S3 + Parquet |
|---|---|---|
| Stockage et calcul | Fortement couplés ; augmenter la capacité impose souvent d'augmenter le calcul | Découplés ; les nœuds de calcul s'adaptent au volume de requêtes |
| Persistance et réplicas | Partitionnement, réplicas et reprise gérés par la base | Délégués au stockage objet sous-jacent |
| Coût de rétention longue | Élevé ; séparation fréquente entre cluster chaud et archive froide peu pratique | Faible ; plusieurs semaines à plusieurs années restent interrogeables sur une même couche |
| Format et écosystème | Format privé lié à un seul moteur | Format colonnaire ouvert, lisible directement par plusieurs moteurs |
| Difficultés principales | Redimensionnement lent, rééquilibrage lourd après panne | Gestion des petits fichiers, visibilité d'écriture, index ponctuels et frais d'API |

## Un exemple concret

Reprenons le service de paiement des articles précédents.

La chaîne de paiement émet chaque jour plusieurs téraoctets d'[événements larges](/fr/posts/wide-events/) et de spans de trace via [OpenTelemetry](/fr/posts/open-telemetry/). Les tableaux de bord quotidiens n'affichent généralement que les 15 dernières minutes, mais lors d'un incident atypique ou d'une revue trimestrielle, l'équipe doit souvent consulter les erreurs d'il y a 25 jours pour un `tenant.id`, une `service.version` et un `payment.channel` précis — le type d'exploration libre décrit dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/).

Avec un cluster sur SSD locaux, le budget limitait souvent les données chaudes à 7 jours ; au-delà, elles étaient supprimées ou archivées à froid. Pour examiner un incident vieux de 25 jours, la seule restauration des données prenait entre une demi-heure et plusieurs heures.

Avec un backend S3 + Parquet :

1. Le Collector envoie les événements larges et les spans vers les nœuds d'ingestion, qui trient en mémoire par `service.name` et horodatage puis écrivent un fichier Parquet dans le stockage objet toutes les quelques dizaines de secondes, pour environ un dixième de la taille du JSON brut ; la compaction en arrière-plan regroupe ensuite ces fichiers en blocs de plus de cent mégaoctets.
2. Les tableaux de bord et recherches sur la dernière heure ou les deux dernières heures touchent directement la mémoire et le cache NVMe local des nœuds de requête, avec des temps de réponse proches d'un cluster sur disques locaux.
3. Pour rechercher les erreurs 502 de la version `2.4.1` sur un canal donné il y a 25 jours, le moteur consulte le manifeste pour localiser les fichiers Parquet de cette journée, lit les Footers afin d'ignorer les Row Groups qui ne contiennent ni 502 ni cette version, puis lance des `Range GET` en parallèle uniquement sur les quatre colonnes `timestamp`, `tenant.id`, `downstream.duration.ms` et `error.type`. Le résultat arrive en quelques secondes.
4. Interroger des données vieilles de 5 minutes ou de 60 jours passe par le même point d'entrée et les mêmes fichiers, sans bascule chaud/froid ni dégel manuel.

## Les coûts et limites incontournables

Cette architecture gagne du terrain, mais elle ne convient pas à tout. Avant de la choisir ou de la déployer, cinq contraintes matérielles doivent être évaluées :

- **Inadaptée aux mises à jour fréquentes ligne par ligne et à l'OLTP à la milliseconde**. Le stockage objet ne supporte pas la modification sur place et Parquet est un format immuable conçu pour les lectures et écritures par lots. Pour des dizaines de milliers de débits de solde, mises à jour d'état individuelles et transactions strictes par seconde, les bases OLTP orientées lignes restent indispensables. Modifier fréquemment des lignes sur Parquet oblige à empiler des fichiers de suppression (*delete files*), ce qui fait vite déraper l'amplification en lecture et le coût de compaction.
- **Les petits fichiers dégradent les performances et gonflent la facture API**. Si les lots vidés sont trop petits, ou si l'on partitionne simultanément par dizaines de milliers de locataires, le stockage objet se remplit rapidement de fichiers de quelques kilo-octets. Non seulement les scans ralentissent fortement, mais le coût des requêtes `PUT`, `GET` et `LIST` peut dépasser celui du stockage lui-même.
- **Visibilité temps réel et queue de latence**. L'écriture par lots implique un délai de quelques secondes à quelques dizaines de secondes avant qu'une donnée n'arrive dans un fichier Parquet. Pour interroger une donnée moins de deux secondes après écriture, le moteur doit fusionner à la volée les données chaudes encore en mémoire ou dans le WAL avec les Parquet historiques sur S3, ce qui ajoute une complexité réelle. Par ailleurs, le stockage objet subit occasionnellement des pics de latence de plusieurs centaines de millisecondes : les tableaux de bord en production et les accès concurrents nécessitent du cache local, du préchargement ou des requêtes redondantes (*hedged requests*), ainsi qu'une isolation stricte de la compaction pour éviter qu'elle ne dispute CPU et bande passante aux requêtes.
- **Les recherches ponctuelles à haute cardinalité exigent des index supplémentaires**. Les bornes Min/Max élaguent très bien les champs ordonnés comme les horodatages, mais servent peu sur des identifiants répartis aléatoirement comme `trace_id`, `order.id` ou `user.id` : l'intervalle Min/Max de presque chaque Row Group recouvre la valeur cherchée. Obtenir des recherches ponctuelles rapides par `trace_id` demande un bon choix de clés de tri, des filtres de Bloom ou des index inversés/secondaires dédiés.
- **Les frais de trafic inter-régions passent facilement inaperçus**. Le stockage objet reste peu cher tant que les nœuds de calcul et le bucket se trouvent dans la même région ; dès qu'on lit de gros volumes d'une région à une autre, les frais de sortie réseau peuvent dominer la facture.

Pour évaluer concrètement un choix de produit ou d'architecture, trois questions suffisent généralement : la charge est-elle majoritairement en ajout continu (*append-only*) avec scans et agrégations sur plages ; la durée de rétention est-elle suffisante (ne garder que 3 jours de données très chaudes entièrement en mémoire réduit beaucoup l'intérêt du stockage objet) ; et le système s'appuie-t-il réellement sur un format de table ouvert, ou se contente-t-il d'utiliser S3 comme un simple disque derrière des métadonnées et des index propriétaires ?

## Quelques idées reçues

- **« S3 a plusieurs dizaines de millisecondes de latence, les requêtes seront forcément lentes »**. Un `GET` isolé est certes plus lent qu'un NVMe local, mais une requête analytique dépend surtout du débit utile après élagage et du taux de succès du cache. Entre le saut de blocs par Footer, les `Range GET` par colonne, les lectures parallèles et le cache local, des temps de réponse sous la seconde ou de quelques secondes sont courants.
- **« Autant mettre du JSON directement dans S3 pour économiser, pourquoi s'embêter avec Parquet »**. Le JSON coûte peu à stocker, mais sans sélection de colonnes, avec une faible compression et sans statistiques par bloc, chaque requête doit télécharger et désérialiser tout le texte. L'économie sur le stockage repart en temps de scan et en CPU.
- **« Passer au stockage objet coûte toujours moins cher que le disque local »**. Seulement si la taille des fichiers est maîtrisée, le cache efficace, et le calcul placé dans la même région que le stockage. Des petits fichiers mal gérés, ou l'absence de cache poussant des tableaux de bord à relire S3 chaque minute, peuvent coûter plus cher en appels API et en calcul que des disques locaux.
- **« Utiliser Parquet supprime le verrouillage fournisseur »**. Le format de fichier ouvert ne couvre que la couche la plus basse. Si le protocole d'ingestion, le catalogue de métadonnées, les index secondaires et le dialecte de requête restent propriétaires, migrer demeure lourd. Ce qui réduit vraiment le verrouillage, c'est d'associer un format de fichier ouvert à un format de table ouvert et à des protocoles d'ingestion standards (comme OTLP en observabilité).

## Résumé

Le basculement des bases analytiques récentes vers S3 + Parquet reflète une répartition des rôles rendue possible par la maturité de l'infrastructure : le stockage objet prend en charge la persistance durable et peu coûteuse, et Parquet prend en charge l'élagage de colonnes, la compression et le filtrage par blocs au niveau fichier. Avec ces deux bases en place, un moteur n'a plus à porter toute la complexité du stockage distribué, le calcul peut s'ajuster à la charge de requêtes, et plusieurs dizaines de téraoctets d'événements larges et de traces restent interrogeables en ligne à un coût soutenable. La gestion des petits fichiers, la jointure avec les données chaudes temps réel, l'indexation des recherches ponctuelles à haute cardinalité et la séparation avec l'OLTP restent néanmoins entières : ce sont souvent ces couches ajoutées au-dessus de S3 et Parquet qui déterminent si un système fonctionne bien au quotidien.

## Pour aller plus loin

- [Documentation officielle Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentation officielle Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentation officielle Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
