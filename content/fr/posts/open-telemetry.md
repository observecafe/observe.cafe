---
title: "Qu'est-ce qu'OpenTelemetry"
date: 2026-12-26T10:00:00+08:00
draft: false
translationKey: open-telemetry
summary: "OpenTelemetry est un standard et un ensemble d'outils d'observabilité indépendant des fournisseurs qui unifie les API d'instrumentation, le protocole de transport et les conventions de nommage pour les métriques, les journaux et les traces. Cet article présente ses origines, le rôle de l'API, du SDK, d'OTLP, du Collector et des conventions sémantiques, ainsi que le parcours des données des applications jusqu'au backend de votre choix."
tags: [opentelemetry, observability, tracing, standards]
categories: [deep-dive]
---

## En une phrase

OpenTelemetry (abrégé OTel) est un standard et un ensemble d'outils d'observabilité open source, indépendant des fournisseurs. Il définit comment instrumenter, transporter et nommer les données de télémétrie, et fournit un SDK unifié ainsi qu'un agent de collecte chargés d'acheminer les métriques, les journaux et les traces de vos applications vers le backend de votre choix.

On peut le voir comme la prise universelle et le conteneur standardisé de l'observabilité. Auparavant, chaque fournisseur imposait sa propre forme de prise et ses propres dimensions de conteneur : une fois branché, on se retrouvait captif. OTel normalise à la fois l'interface et le conditionnement. La cargaison vous appartient toujours ; le choix de l'entrepôt de destination vous revient entièrement.

## Pourquoi il existe

Pour comprendre OTel, il faut revenir sur la période de fragmentation des standards à laquelle il a mis fin.

- Vers 2016, Uber lance OpenTracing pour unifier l'API de traçage distribué : les applications s'instrumentent face à une interface standard, tandis que le backend derrière — Jaeger ou Zipkin — reste un choix de déploiement.
- En 2018, Google publie OpenCensus, une autre bibliothèque d'instrumentation unifiée au périmètre plus large, couvrant à la fois les métriques et les traces.
- Les deux projets se recoupent et se font concurrence, obligeant les utilisateurs à choisir entre deux standards. En 2019, ils fusionnent pour donner naissance à OpenTelemetry, accepté au sein de la CNCF en mai de la même année.
- Le signal Traces atteint sa version stable 1.0 en 2021, tandis que les métriques et les journaux mûrissent au fil des années suivantes ; le projet passe au stade « incubating » de la CNCF en août 2021. En mai 2026, OpenTelemetry obtient le statut « graduated », rejoignant les projets les plus matures de la CNCF.

Le problème d'origine était le verrouillage fournisseur : une application instrumentée avec le SDK d'un fournisseur A voyait son format de données, sa logique d'échantillonnage et l'API de son backend entièrement liés à ce fournisseur. Changer de backend — passer d'un SaaS commercial à une instance auto-hébergée de Jaeger/Tempo, ou changer de fournisseur cloud — impliquait souvent de réécrire toute l'instrumentation, au risque de perdre la corrélation entre journaux, métriques et traces. L'objectif d'OTel était de découpler l'instrumentation du backend : instrumenter contre des API standard, envoyer les données via un protocole standard et laisser n'importe quel backend les recevoir.

## Ce qu'il unifie

OTel ne se réduit pas à un SDK. Il unifie quatre éléments.

**Un modèle de signaux unifié.** Les métriques, les journaux et les traces constituent les trois signaux fondamentaux, auxquels s'ajoutent de nouveaux signaux comme les profils (Profiles). Ils ne sont plus collectés en silos : les Spans d'une même Trace, les journaux et les métriques issus d'une même requête partagent un contexte commun et des attributs de ressource, ce qui permet de naviguer de l'un à l'autre. C'est le principe de corrélation entre signaux évoqué dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/), dont OTel fournit le socle normatif.

**Des conventions de champs unifiées : les conventions sémantiques.** Un format commun ne suffit pas. Si un fournisseur A nomme un champ `http.url` et un fournisseur B l'appelle `url`, les données ne s'alignent toujours pas. OTel définit un vocabulaire d'attributs normalisés tels que `service.name`, `http.request.method`, `http.response.status_code`, `http.route` et `db.system`, avec des conventions dédiées à HTTP, aux bases de données, au RPC et à la messagerie. Tous les backends lisent le même vocabulaire, ce qui rend les tableaux de bord et les requêtes réutilisables.

**Un protocole de transport unifié : OTLP.** L'OpenTelemetry Protocol repose sur Protobuf, fonctionne sur gRPC ou HTTP, et spécifie l'encodage et le regroupement par lots des signaux. Tout backend compatible OTLP peut recevoir ces données. C'est devenu le standard de fait du secteur, et la plupart des plateformes d'observabilité majeures acceptent désormais OTLP nativement.

**Un pipeline de collecte unifié : le Collector.** Le Collector est un agent autonome écrit en Go, placé entre les applications et les backends, selon une architecture `receivers → processors → exporters` : il reçoit de l'OTLP ou d'autres formats, puis regroupe par lots, filtre, masque les données sensibles, enrichit les attributs, applique l'échantillonnage de queue (tail-based sampling) et achemine le flux vers un ou plusieurs backends.

## Comment circulent les données

Un parcours typique ressemble à ceci :

À l'intérieur du processus applicatif, l'API définit quoi enregistrer — Spans, Meters, LogRecords — tandis que le SDK produit les données, les échantillonne et les regroupe par lots en leur attachant une Resource décrivant leur origine : nom du service, version, identifiant d'instance, environnement de déploiement. Lorsque la requête franchit une frontière de service, le contexte contenant le trace ID et le span ID est propagé via l'en-tête HTTP `traceparent` défini par la spécification W3C Trace Context (recommandation W3C depuis 2020). Le service en aval extrait ce contexte et crée des Spans enfants, reconstituant ainsi une Trace complète.

```text
App A (SDK/Agent) ──OTLP──▶ Collector ──▶ Backends de traces / métriques / journaux
App B (SDK/Agent) ──OTLP──↗
```

Le Collector est généralement déployé selon l'un des deux modes suivants :

- **Agent** : colocalisé avec l'application, par exemple en DaemonSet ou en Sidecar, pour recevoir et traiter le trafic local avant de le transmettre.
- **Gateway** : déployé indépendamment dans le cluster, agrégeant les flux de nombreux Agents et centralisant l'échantillonnage de queue, le routage et la gestion des identifiants d'accès.

Voici une configuration minimale du Collector :

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch:
  resource:
    attributes:
      - key: deployment.environment
        value: prod
exporters:
  otlp:
    endpoint: backend:4317
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [otlp]
```

Il est également possible d'instrumenter sans modifier le code source. En ajoutant l'agent Java officiel à la commande de démarrage, les frameworks HTTP, clients de bases de données et appels RPC courants sont instrumentés automatiquement :

```bash
java -javaagent:opentelemetry-javaagent.jar -jar payment-service.jar
```

## Un exemple concret

Reprenons l'incident de hausse des échecs de paiement présenté dans l'article précédent. Le service de paiement est écrit en Java et le service de commandes en Python. Auparavant, chaque équipe utilisait le SDK d'un fournisseur différent : les traces vivaient sur une plateforme A, les métriques sur une plateforme B, les journaux sur une plateforme C, et en cas d'incident il fallait tout recaler à la main à l'aide d'horodatages et de paramètres manuels.

Avec OTel :

1. Le service de paiement Java attache l'agent d'instrumentation automatique, et le service de commandes Python utilise le SDK OTel en n'ajoutant dans le code que quelques attributs métier, comme le canal de paiement et le code d'erreur.
2. Les deux services propagent le contexte via l'en-tête `traceparent`, si bien que la chaîne passerelle → commandes → paiement → canal de paiement se retrouve dans une seule Trace avec des attributs normalisés comme `service.name` et `http.route`.
3. Tous les signaux transitent en OTLP vers le Collector, qui ajoute `deployment.environment`, regroupe les données par lots et applique un échantillonnage conservant les requêtes en erreur, avant d'exporter vers les backends auto-hébergés de traces et de métriques de l'équipe.
4. Lors de l'investigation, on commence par découper les métriques par version et par canal, on bascule par Trace ID sur le Span du service de paiement, puis on corrèle les journaux de cette même Trace pour lire le détail du dépassement de délai en aval — exactement le cheminement décrit dans l'article précédent.

Si l'équipe remplace plus tard un SaaS commercial par une plateforme auto-hébergée — ou inversement — il suffit en général de modifier la configuration des exporters du Collector. Le code d'instrumentation dans les applications ne bouge pas. C'est là la valeur pratique du découplage.

## Idées reçues courantes

- **« OTel n'est qu'un outil de traçage distribué. »** Il couvre les métriques, les journaux et les traces, avec les profils et d'autres signaux en cours d'ajout. Le traçage est simplement sa partie la plus connue.
- **« OTel est un backend ou une plateforme APM. »** Non. Il ne stocke pas, n'interroge pas, n'alerte pas et ne visualise pas : c'est le rôle du backend. OTel résout la collecte et le transport des données — davantage comme le réseau postal et l'emballage standardisé que comme le bureau de poste lui-même.
- **« Intégrer le SDK suffit pour avoir de l'observabilité. »** L'observabilité est une propriété du système. Les taux d'échantillonnage, les champs de conventions sémantiques retenus, la complétude des étiquettes de Resource, l'intégrité de la propagation de contexte et la conception du Collector déterminent tous si les données permettent réellement de creuser. L'instrumentation n'est que la première étape.
- **« Le Collector est obligatoire. »** Non ; le SDK peut envoyer directement de l'OTLP à un backend. En production, on déploie cependant presque toujours un Collector, car le traitement centralisé, les tentatives de réémission, la limitation de débit, l'échantillonnage de queue, l'isolation des secrets et le routage multi-backends s'y concentrent, évitant de configurer des identifiants dans chaque application.
- **« L'instrumentation automatique remplace entièrement l'instrumentation manuelle. »** Les agents couvrent les frameworks standard HTTP, bases de données et RPC, mais la sémantique métier — montant de la commande, canal, tenant, codes d'erreur métier — nécessite toujours l'API, tout comme les protocoles non standard.
- **« L'indépendance vis-à-vis des fournisseurs signifie que tous les backends sont interchangeables. »** La neutralité du protocole règle le transport et l'ingestion ; les backends restent très différents en matière de capacités de requête, de rétention, d'alerting et de tarification. Les conventions sémantiques et la politique d'échantillonnage exigent toujours une gouvernance, sans quoi les données resteront inexploitables et mal alignées quel que soit le backend.

## Maturité actuelle

En 2026, OTel est le standard de fait de l'observabilité cloud-native : la CNCF a annoncé sa graduation en mai 2026, et les principaux éditeurs comme les projets open source prennent largement en charge OTLP. Au niveau des spécifications, le cœur des traces et des métriques, le protocole ainsi que l'API et le SDK Logs Bridge sont stables, mais la maturité varie selon les langages : la prise en charge des journaux est stable en Java, Go, .NET et PHP, tandis que Python et JavaScript comblent encore leur retard ; le signal Profiles reste en cours de développement.

La collecte s'élargit également. Au-delà des SDK et des agents automatiques, la communauté a publié la première version alpha d'OpenTelemetry eBPF Instrumentation (OBI) en novembre 2025, qui s'appuie sur eBPF pour collecter la télémétrie de manière non intrusive au niveau du noyau — un atout précieux pour le code non modifiable et les environnements polyglottes.

## En résumé

OpenTelemetry est le standard unifié des données d'observabilité : l'API et le SDK gèrent l'instrumentation, OTLP assure le transport, les conventions sémantiques fournissent un vocabulaire partagé, le Collector centralise le traitement, et le choix du backend vous appartient. Né de la fusion d'OpenTracing et d'OpenCensus, sa valeur essentielle est de découpler l'instrumentation des fournisseurs et de faire circuler les trois signaux avec un contexte commun pour pouvoir naviguer entre eux. Ses limites comptent tout autant : ce n'est pas une plateforme, il ne remplace pas un backend, et intégrer un SDK ne suffit pas à lui seul à rendre un système observable.

Les articles suivants s'appuieront sur cette base : fonctionnement concret de la propagation de contexte, choix des stratégies d'échantillonnage, structuration des journaux et corrélation avec les Traces, et exploitation du Collector en production.

## Pour aller plus loin

- [OpenTelemetry Docs — Concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Status (maturité par langage)](https://opentelemetry.io/status/)
- [OpenTelemetry is a CNCF Graduated Project](https://opentelemetry.io/blog/2026/otel-graduates/)
- [CNCF — Page du projet OpenTelemetry](https://www.cncf.io/projects/opentelemetry/)
- [Spécification W3C Trace Context](https://www.w3.org/TR/trace-context/)
