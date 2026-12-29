---
title: "Pourquoi les nouvelles bases analytiques choisissent S3 + Parquet"
date: 2026-12-29T11:30:00+08:00
draft: false
translationKey: s3-and-parquet
summary: "De plus en plus de bases de données analytiques, de moteurs de séries temporelles et de backends d'observabilité convergent vers le stockage objet (protocole S3) combiné à Apache Parquet. Cet article explique pourquoi le stockage couplé atteint ses limites à grande échelle, ce qu'apportent S3 et Parquet, comment fonctionne un moteur orienté stockage objet et où se situent ses compromis réels."
tags: [storage, parquet, s3, observability, architecture]
categories: [deep-dive]
---

## En une phrase

Les nouvelles bases de données analytiques, les moteurs de séries temporelles et les backends de journaux, de traces et d'événements larges convergent vers le stockage objet (protocole S3) et Apache Parquet pour une raison simple : ils délèguent les deux composants les plus coûteux et difficiles à maintenir d'une base — la persistance durable et le format de fichier sur disque — à des standards de fait, afin de concentrer le moteur sur la mise en tampon d'écriture, l'indexation, le cache et l'exécution des requêtes.

Il ne s'agit pas seulement d'économiser sur le stockage, mais d'un déplacement du centre de gravité de l'architecture : les données résident nativement sur un stockage objet peu coûteux et élastique, les nœuds de calcul deviennent sans état et scalables à la demande, et les fichiers ne sont plus enfermés dans un moteur unique.

## Pourquoi le stockage traditionnel s'essouffle à grande échelle

Historiquement, construire une base distribuée d'analyse ou d'observabilité revenait à bâtir sa propre couche de stockage : attacher des SSD locaux ou des volumes blocs à chaque nœud, implémenter le partitionnement, la réplication et le basculement sur panne, puis concevoir un format binaire propriétaire.

Ce modèle fonctionne bien sur de petits volumes, mais dès que l'on passe au téraoctet ou au pétaoctet, trois tensions apparaissent rapidement :

- **Le couplage calcul-stockage gonfle la facture**. Passer d'une rétention de 7 jours à 90 jours ne revient presque jamais à ajouter simplement des disques : il faut ajouter des nœuds complets avec CPU et mémoire, en payant une puissance de calcul inactive pour conserver des données froides rarement consultées.
- **La charge d'exploitation reste lourde**. La panne d'un nœud déclenche des reconstructions de réplicas, tout redimensionnement déplace des téraoctets de partitions et la réplication inter-zones consomme de la bande passante tout en exposant au split-brain. Les équipes passent une grande partie de leur énergie à sécuriser les octets sur disque plutôt qu'à accélérer les requêtes.
- **Les données restent enfermées dans un format propriétaire**. Une fois écrites dans les fichiers privés d'un moteur, ni les autres outils d'analyse, ni les traitements par lots, ni les scripts d'audit ne peuvent les lire directement, imposant des pipelines d'exportation et des copies redondantes.

En observabilité, ce déséquilibre est encore plus marqué. Les journaux, les traces distribuées et les [événements larges](/fr/posts/wide-events/) arrivent à très haut débit avec des dizaines ou centaines d'attributs par enregistrement. Plus de 95 % ne seront peut-être jamais relus après l'ingestion, mais lors d'un incident ou d'une revue mensuelle de [SLO](/fr/posts/service-level-objectives/), on attend tout de même une analyse en quelques secondes sur n'importe quelle dimension à haute cardinalité. Maintenir tout cet historique sur des clusters de disques locaux coûteux devient vite intenable.

## Pourquoi S3 (stockage objet)

On ne choisit pas le stockage objet parce qu'il est rapide. Au contraire : la latence d'une requête unitaire se compte en dizaines de millisecondes, les fichiers ne sont pas modifiables sur place et il n'existe pas de sémantique POSIX. Il l'emporte sur trois propriétés d'ingénierie fondamentales.

**1. Un ordre de grandeur moins cher et durable par défaut.** On paie uniquement les octets stockés sans provisionner de capacité disque pour les pics, à une fraction du coût mensuel par Go du stockage bloc cloud. L'encodage d'effacement multi-zones, la réplication et le remplacement matériel sont gérés en dessous, déchargeant la base de sa propre machinerie complexe de réplication et de rééquilibrage.

**2. Une véritable séparation entre stockage et calcul.** Dès que la source de vérité unique réside dans le stockage objet, les nœuds de calcul ne portent plus des téraoctets d'état. En pic de requêtes, on démarre en quelques secondes des nœuds sans état pour scanner en parallèle, puis on redescend au minimum en période calme ; si une machine tombe, on la remplace sans attendre des heures de reconstruction.

**3. Un débit agrégé élevé via un protocole universel.** On juge souvent le stockage objet « lent » en confondant latence et débit. Les réseaux cloud modernes offrent couramment des dizaines à plus de 100 Gbps ; l'article VLDB 2023 *Exploiting Cloud Object Storage for High-Performance Analytics* a montré qu'avec des lectures concurrentes par grands blocs, un moteur interrogeant directement le stockage objet approche le débit d'entrepôts adossés à des caches SSD locaux. En parallèle, l'API S3 est devenue un standard universel disponible dans le cloud public, le cloud privé et sur site : s'appuyer sur `PUT`, `GET` et `Range GET` permet de déployer presque partout.

## Pourquoi Parquet (format de fichier colonnaire)

S3 seul ne suffit pas. Déposer du JSON brut ou des logs texte directement dans le stockage objet réduit le prix du stockage, mais chaque requête oblige à télécharger des fichiers entiers et à les analyser ligne par ligne, saturant réseau et CPU.

Apache Parquet comble l'autre moitié du problème : lire le moins de données possible et scanner vite par-dessus un stockage à latence élevée. La structure interne d'un fichier Parquet ressemble à ceci :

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

Quatre propriétés de cette organisation s'accordent naturellement avec le stockage objet :

- **Élagage de colonnes avec HTTP `Range GET`**. Une requête n'a généralement besoin que de trois ou quatre colonnes sur quatre-vingts (horodatage, code de statut, canal, durée). Le moteur lit le Footer en fin de fichier pour récupérer les offsets exacts de ces colonnes, puis ne télécharge que ces plages d'octets via `Range GET`, sans transférer les autres colonnes sur le réseau. Pour des [événements larges](/fr/posts/wide-events/) riches en attributs, c'est un ajustement parfait.
- **Compression élevée réduisant coût et bande passante**. Les valeurs d'une même colonne partagent le même type et se répètent souvent, rendant très efficaces l'encodage par dictionnaire, RLE (run-length encoding) et l'encodage delta avant même d'appliquer Zstd ou Snappy. Les événements structurés écrits en Parquet occupent souvent près d'un dixième de la taille du JSON brut, réduisant à la fois la facture de stockage et le volume lu sur le réseau.
- **Statistiques intégrées pour l'élagage de blocs (predicate pushdown)**. Le Footer et le Page Index stockent le minimum, le maximum et le nombre de valeurs nulles de chaque Row Group et Page, avec des filtres de Bloom optionnels. Lors d'un filtrage par plage horaire, code HTTP ou service, la seule lecture du Footer permet d'ignorer l'essentiel des blocs non pertinents avant de télécharger leurs données.
- **Standard ouvert et exécution vectorisée**. L'agencement colonnaire s'aligne directement sur les formats colonnaires en mémoire (comme Apache Arrow) et les instructions SIMD des processeurs, permettant d'agréger par lots sans reconstruire d'objets ligne par ligne. Le format étant ouvert, les mêmes fichiers peuvent être interrogés par le moteur temps réel comme par des traitements hors ligne ou des scripts, sans enfermement.

## L'assemblage : à quoi ressemble une architecture « stockage objet d'abord »

S3 fournit la persistance peu coûteuse de gros objets immuables et Parquet l'organisation colonnaire efficace, mais aucun des deux ne résout seul l'écriture temps réel, l'explosion des petits fichiers, la cohérence transactionnelle ou la latence sur données chaudes. Les architectures modernes orientées stockage objet (souvent appelées *zero-disk*) ajoutent généralement quatre couches par-dessus :

```text
Flux d'écriture (OTLP / SQL / Batch)
        │
        ▼
  Nœuds d'ingestion (tampon mémoire + WAL sur disque/objet pour durabilité)
        │  Regrouper, trier, encoder en colonnes, PUT périodique
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │               Stockage objet (protocole S3)              │
  │    Fichiers Parquet immuables + Manifeste (Manifest)     │
  └───────────────┬──────────────────────────────────┬───────┘
                  │ Compaction en arrière-plan       │ Range GET (par colonne/bloc)
                  ▼                                  ▼
     Fusionner petits fichiers / purger     Nœuds sans état (+ cache NVMe/RAM local)
```

1. **Tampon d'écriture et WAL** : Les enregistrements ne sont pas envoyés un par un dans S3. Les nœuds d'ingestion accumulent des lots en mémoire par fenêtre de temps ou partition tout en les journalisant dans un WAL (de plus en plus souvent écrit lui aussi par petits lots sur stockage objet à faible latence ou sur une couche de journalisation légère) pour éviter toute perte. Dès qu'un seuil de taille ou de durée est atteint, le lot est encodé en Parquet et envoyé en un seul `PUT`.
2. **Compaction en arrière-plan** : Des vidages fréquents créent inévitablement de nombreux petits fichiers Parquet, dégradant les scans et gonflant les frais d'API. Des travailleurs sans état fusionnent en arrière-plan ces petits fichiers en blocs ordonnés de quelques dizaines à centaines de mégaoctets, triés par temps et dimensions chaudes pour affiner le filtrage Min/Max, tout en purgeant les données expirées.
3. **Manifeste de métadonnées et couche transactionnelle** : Le stockage objet n'offrant pas de transactions multi-fichiers natives, la base tient un manifeste léger — ou s'appuie sur un format de table ouvert comme Apache Iceberg — listant les fichiers Parquet actifs d'un instantané et leurs plages de couverture. Une fois les fichiers écrits, le manifeste est mis à jour de façon atomique afin que les lecteurs voient toujours un instantané cohérent.
4. **Le disque local redevient un pur cache** : Les nœuds de requête utilisent toujours des SSD NVMe locaux et la RAM pour cacher les blocs chauds et les Footers, mais le disque local ne porte plus l'unique copie des données. Un succès en cache répond en moins d'une seconde ; en cas de redémarrage ou de remplacement d'un nœud, le cache se recharge simplement depuis S3.

Face à l'architecture classique, la différence ressort nettement :

| Dimension | Stockage local / bloc traditionnel | Architecture découplée S3 + Parquet |
|---|---|---|
| Stockage et calcul | Fortement couplés ; plus de capacité impose souvent plus de calcul | Complètement découplés ; les nœuds de calcul scalent à la demande |
| Durabilité et réplicas | Gérés par la base (sharding, réplicas, basculement) | Délégués à la couche de stockage objet |
| Coût de rétention longue | Élevé ; impose souvent cluster chaud + archive froide non interrogeable | Faible ; des mois ou années restent interrogeables sur une seule couche |
| Format et écosystème | Format propriétaire lié à un moteur unique | Format colonnaire ouvert partageable entre plusieurs moteurs |
| Défis principaux | Scalabilité lente et rééquilibrage lourd sur panne | Petits fichiers, visibilité d'écriture, index ponctuels et frais d'API |

## Vu sous l'angle de l'observabilité : un exemple concret

Reprenons le service de paiement des articles précédents.

Chaque jour, la chaîne de paiement émet plusieurs téraoctets d'[événements larges](/fr/posts/wide-events/) et de Spans via [OpenTelemetry](/fr/posts/open-telemetry/). Les tableaux de bord d'astreinte regardent surtout les 15 dernières minutes, mais lors d'un incident complexe ou d'un bilan trimestriel, l'équipe doit souvent inspecter les erreurs d'il y a 25 jours en filtrant par `tenant.id`, `service.version` et `payment.channel` — exactement l'exploration ad hoc décrite dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/).

Sur un cluster traditionnel à SSD locaux, le budget limite fréquemment la rétention chaude à 7 jours ; au-delà, les données sont supprimées ou déplacées dans une archive froide compressée, et analyser une journée vieille de 25 jours impose une demi-heure voire plusieurs heures de réimportation.

Avec un backend S3 + Parquet, le parcours se simplifie :

1. Les Collectors envoient les événements larges et les Spans vers la couche d'ingestion, qui regroupe et trie par `service.name` et horodatage avant d'écrire des fichiers Parquet toutes les quelques dizaines de secondes, à environ un dixième de la taille du JSON brut ; la compaction en arrière-plan les fusionne en blocs de centaines de mégaoctets.
2. Les requêtes habituelles sur la dernière heure ou les deux dernières heures touchent le cache local RAM/NVMe des nœuds de requête, avec une réactivité quasiment identique à celle d'un cluster sur disque local.
3. Quand il faut remonter sur des erreurs 502 de la version `2.4.1` sur un canal précis vieilles de 25 jours, le moteur lit le manifeste pour cibler les fichiers Parquet de ce jour, inspecte les Footers pour écarter les Row Groups sans 502 ni version `2.4.1`, puis lance en parallèle des `Range GET` sur quatre colonnes seulement (`timestamp`, `tenant.id`, `downstream.duration.ms`, `error.type`), renvoyant le résultat en quelques secondes.
4. Interroger des données vieilles de 5 minutes ou de 60 jours passe par la même interface et les mêmes données, sans migration chaud/froid ni restauration manuelle.

## Pas une solution miracle : coûts et limites réels

Cette combinaison se répand vite, mais elle comporte cinq limites bien concrètes à évaluer avant l'adoption :

- **Inadapté aux mises à jour fréquentes par ligne et à l'OLTP en millisecondes**. Le stockage objet est immuable et Parquet est un format colonnaire orienté lots. Pour des dizaines de milliers de mises à jour transactionnelles par seconde sur des lignes individuelles, les bases OLTP orientées lignes restent irremplaçables. Modifier fréquemment des lignes sur Parquet accumule des fichiers de suppression (*delete files*) qui font exploser l'amplification de lecture et la compaction.
- **Piège des petits fichiers et frais d'appels API**. Écrire des lots trop petits — ou partitionner trop finement sur des dizaines de milliers de locataires simultanés — inonde le stockage objet de fichiers de quelques kilo-octets. Les performances de scan s'effondrent et les frais de requêtes `PUT`, `GET` et `LIST` peuvent dépasser le coût de stockage lui-même.
- **Délai de visibilité et queue de latence**. La mise en lots introduit un décalage de quelques secondes à quelques dizaines de secondes avant que les données n'atteignent Parquet. Offrir une visibilité quasi temps réel impose de fusionner à la volée les tampons mémoire/WAL avec les fichiers Parquet déjà présents sur S3, ce qui complexifie le moteur. De plus, le stockage objet connaît parfois des pics de latence de plusieurs centaines de millisecondes qui demandent cache local, préchargement ou requêtes redondantes (*hedged requests*).
- **Les recherches ponctuelles à haute cardinalité exigent des index complémentaires**. Les statistiques Min/Max filtrent très bien les champs ordonnés comme les horodatages, mais deviennent presque inopérantes sur des identifiants aléatoires comme `trace_id`, `order.id` ou `user.id`, dont la plage de presque chaque Row Group recouvre la valeur recherchée. Des recherches ponctuelles rapides par `trace_id` nécessitent encore un bon choix de clés de tri, des filtres de Bloom ou des index inversés secondaires.
- **Trafic inter-régions et frais de sortie**. Le stockage objet reste bon marché tant que calcul et stockage partagent la même région ; scanner de gros volumes à travers différentes régions peut transformer le transfert réseau en principal poste de dépense.

## Quatre critères pratiques d'évaluation et d'adoption

Pour évaluer une base de données ou un backend d'observabilité reposant sur S3 + Parquet, quatre vérifications aident à distinguer une architecture solide d'un simple argument commercial :

**1. Vérifier d'abord le profil lecture/écriture.** Une ingestion majoritairement par ajout (*append-only*) associée à des scans et agrégations par temps ou dimensions — journaux, traces, métriques, événements larges, analytique d'événements, entrepôts — correspond parfaitement à ce modèle ; les mises à jour concurrentes en place, non.

**2. Estimer la durée de rétention et le ratio chaud/froid.** Si l'usage ne demande que 3 jours de données brûlantes maintenues en RAM, le gain du stockage objet reste modéré. S'il faut garder 30 jours, 90 jours ou plusieurs années consultables ponctuellement, le découplage stockage/calcul change l'économie du système.

**3. Mesurer le cache, la visibilité immédiate et l'isolation de la compaction.** Ne testez pas uniquement des scans à froid. Vérifiez trois points : si un événement écrit il y a 2 secondes est interrogeable, si le taux de succès du cache tient sous des tableaux de bord concurrents, et si la compaction en arrière-plan ne vole pas CPU et bande passante aux requêtes en direct.

**4. Vérifier si l'ouverture est réelle.** Deux systèmes reposant tous deux sur S3 + Parquet peuvent différer profondément : l'un adopte un format de table ouvert comme Iceberg avec des fichiers lisibles par d'autres moteurs ; l'autre n'utilise S3 que comme disque brut derrière des métadonnées, des index et un chiffrement propriétaires. Si limiter le verrouillage fournisseur compte pour vous, vérifiez ce point dès le départ.

## Idées reçues courantes

- **« S3 a une latence de plusieurs dizaines de millisecondes, donc les requêtes sont forcément lentes. »** Latence et débit sont deux grandeurs distinctes. Un `GET` isolé est plus lent qu'un NVMe local, mais l'élagage par Footer, le `Range GET` colonnaire, le parallélisme et le cache local produisent couramment des réponses analytiques sous la seconde ou en quelques secondes.
- **« Stocker du JSON brut dans S3 coûte tout aussi peu cher, pourquoi s'embêter avec Parquet ? »** Le JSON réduit le prix au gigaoctet mais reporte le coût et l'attente sur chaque requête : pas d'élagage de colonnes, faible compression et aucune statistique de bloc, donc téléchargement et analyse complets à chaque lecture. Parquet est ce qui rend le stockage bon marché réellement exploitable.
- **« S3 + Parquet va remplacer toutes les bases de données. »** Il redessine les bases analytiques, les séries temporelles et les backends d'observabilité, mais ne remplace pas les bases OLTP transactionnelles. Leurs profils d'accès sont fondamentalement différents et les deux coexisteront durablement.
- **« Le stockage objet est toujours moins cher que le disque local. »** Seulement si la taille des fichiers est maîtrisée, si le cache évite des rescans permanents et si calcul et stockage restent dans la même région. Des petits fichiers incontrôlés ou des tableaux de bord sans cache rescannant S3 chaque minute peuvent coûter plus cher en API et en calcul que des disques locaux.
- **« Utiliser Parquet supprime automatiquement tout verrouillage fournisseur. »** Un format de fichier ouvert n'est que la couche la plus basse. Si le protocole d'ingestion, le catalogue de métadonnées, les index secondaires et le dialecte de requête restent propriétaires, la migration reste coûteuse ; la portabilité réelle vient de l'association format ouvert, format de table ouvert et protocoles standard (comme OTLP en observabilité).

## Résumé

Les nouvelles bases analytiques convergent vers S3 + Parquet non par effet de mode, mais par division naturelle du travail sur une infrastructure cloud arrivée à maturité : le stockage objet transforme la persistance bon marché, élastique et durable en commodité, et Parquet fait de l'élagage de colonnes, de la forte compression, des statistiques par bloc et de l'interopérabilité ouverte un standard de fichier. S'appuyer sur ces deux briques libère les moteurs du poids le plus lourd du stockage distribué, rend la couche de calcul sans état et élastique, et permet enfin de garder des dizaines de téraoctets d'événements larges et de traces en ligne à un coût soutenable. Les limites restent réelles — gestion des petits fichiers, visibilité quasi temps réel, indexation des recherches ponctuelles à haute cardinalité et frontière avec l'OLTP — et c'est précisément là que se juge la qualité d'ingénierie d'un moteur.

## Pour aller plus loin

- [Documentation officielle Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [Documentation officielle Apache Arrow — Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [Documentation officielle Apache Iceberg — Table Specification](https://iceberg.apache.org/spec/)
- Dominik Durner, Viktor Leis, Thomas Neumann, *Exploiting Cloud Object Storage for High-Performance Analytics* (PVLDB, Vol. 16, No. 11, 2023)
- Xinyu Zeng et al., *An Empirical Evaluation of Columnar Storage Formats* (PVLDB, 2023)
