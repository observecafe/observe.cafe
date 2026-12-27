---
title: "Qu'est-ce qu'eBPF"
date: 2026-12-27T14:30:00+08:00
draft: false
translationKey: ebpf
summary: "eBPF est un moteur d'exécution en bac à sable au sein du noyau Linux qui collecte des signaux réseau, appels système, protocoles applicatifs et profilage continu sans modifier ni le code source du noyau ni celui des applications. Cet article explique ses origines et son fonctionnement, puis détaille son rôle dans l'instrumentation sans code, le profilage continu, le diagnostic noyau et son articulation avec OpenTelemetry et les wide events."
tags: [ebpf, linux, observability, profiling, instrumentation]
categories: [deep-dive]
---

## En une phrase

eBPF (*Extended Berkeley Packet Filter*) est un mécanisme d'exécution contrôlé en bac à sable intégré au noyau Linux. Il permet de charger dynamiquement dans le noyau de petits programmes événementiels pour observer — ou modifier — le réseau, les appels système et l'exécution de fonctions, sans toucher au code source du noyau, sans compiler de modules noyau et sans modifier le code des applications.

Dans le domaine de l'observabilité, on peut le voir comme une couche de sondes intégrée au système d'exploitation : au lieu d'injecter un SDK dans chaque processus applicatif pour voir les requêtes et les performances, on se place à la frontière du noyau partagée par tous les processus afin d'obtenir une vue unifiée de ce qui se passe sur l'hôte.

## Pourquoi il existe

Avant eBPF, observer ou étendre le noyau Linux obligeait à choisir entre deux voies inconfortables.

La première consistait à modifier le code source du noyau, attendre l'intégration en amont et mettre à niveau les noyaux — un cycle qui se compte en années. La seconde passait par l'écriture de modules noyau chargeables (LKM). Ces modules sont flexibles, mais ils s'exécutent avec tous les privilèges du noyau : un seul déréférencement de pointeur nul ou une boucle infinie peut provoquer un *kernel panic* sur toute la machine, et il faut souvent les recompiler à chaque changement de version du noyau.

De son côté, l'instrumentation applicative a ses propres angles morts. Un cluster de production fait couramment cohabiter des services en Go, Java, Python, Rust et C++, ainsi que des bases de données sur étagère, des proxys inverses et des binaires tiers. Intégrer un SDK dans chaque processus, maintenir les versions alignées et déployer les mises à jour demande un effort d'ingénierie important. Quant aux proxys propriétaires ou aux anciens binaires dont le code source n'est pas disponible, l'instrumentation applicative n'est même pas envisageable.

Le nom eBPF vient du BPF classique (cBPF), créé en 1992 pour le filtrage de paquets (le mécanisme derrière `tcpdump`). À partir de 2014 environ (Linux 3.18), la communauté l'a étendu en une architecture à registres et un moteur d'exécution généraliste capable de s'attacher non seulement aux paquets réseau, mais aussi aux fonctions du noyau, aux *tracepoints*, aux événements de performance et aux fonctions de l'espace utilisateur. Au fil de la dernière décennie, eBPF est devenu un socle pour trois domaines cloud-native : le réseau, la sécurité à l'exécution et l'observabilité. Cet article se concentre sur son rôle en observabilité.

## Comment il fonctionne

Du bytecode jusqu'à la télémétrie, un programme eBPF traverse quatre étapes clés : les points d'accroche (*hooks*), le vérificateur (*verifier*), la compilation JIT et les canaux de données.

```text
Chargeur en espace utilisateur (bytecode)
        │
        ▼
  ┌──────────────┐   Vérifie les bornes mémoire, pointeurs nuls, terminaison
  │ Vérificateur │───────────────────────────────▶ Rejeté si non sûr
  └──────┬───────┘
         │ Validé
         ▼
  ┌──────────────┐   Compile en instructions natives de l'hôte
  │     JIT      │
  └──────┬───────┘
         ▼
  Attaché aux hooks noyau/utilisateur (kprobe / tracepoint / uprobe / perf / socket)
         │
         ▼  Écrit lors du déclenchement d'un événement
  eBPF Maps / Ring Buffer ──▶ Agent utilisateur ──▶ Backends Métriques / Traces / Profils
```

- **Points d'accroche (*hooks*)** : les programmes eBPF ne tournent pas dans une boucle d'arrière-plan ; ils sont déclenchés par des événements. Les hooks les plus courants incluent l'entrée et la sortie de fonctions noyau (`kprobe`/`kretprobe`), les points de trace stables du noyau (`tracepoint`), les sondes sur fonctions de l'espace utilisateur (`uprobe`), les sockets et chemins de données réseau (`socket`, `tc`, `XDP`), ainsi que les événements de performance cadencés par minuterie (`perf_event`).
- **Vérificateur (*verifier*)** : c'est ce qui rend viable l'exécution de code personnalisé dans un noyau de production. Avant de charger un programme, le vérificateur du noyau analyse statiquement chaque chemin d'exécution pour garantir l'absence d'accès mémoire hors bornes, l'absence de registres non initialisés et la terminaison bornée de chaque boucle. Tout programme non sûr est rejeté d'emblée plutôt que de risquer un plantage de l'hôte.
- **Compilation JIT** : le bytecode validé est compilé à la volée en instructions CPU natives pour l'architecture de la machine, et s'exécute à une vitesse proche du code noyau natif.
- **Maps et Ring Buffer** : après avoir agrégé des compteurs ou extrait les champs utiles d'un événement dans l'espace noyau, le programme transmet les données à un agent en espace utilisateur via des *Maps* clé-valeur ou un *Ring Buffer*. Agréger compteurs et histogrammes directement dans le noyau réduit fortement le volume de données copiées entre l'espace noyau et l'espace utilisateur.

Les premiers workflows eBPF nécessitaient la présence des en-têtes noyau sur chaque hôte cible pour compiler les programmes à la volée. Les versions ultérieures de Linux ont introduit BTF (*BPF Type Format*) et CO-RE (*Compile Once – Run Everywhere*), permettant à un programme compilé une seule fois d'ajuster automatiquement les décalages de structures noyau au chargement — ce qui simplifie nettement le déploiement en production.

## Quels problèmes il résout en observabilité

L'instrumentation applicative vous dit ce que le code choisit de signaler. Pourtant, de nombreux incidents de production se nichent dans les interstices hors du code applicatif : pertes de paquets dans la pile réseau du noyau, famine CPU causée par un conteneur voisin trop gourmand, dépassements de délai DNS intermittents, threads bloqués sur des descripteurs de fichiers ou des verrous, ou encore passerelle tierce et service historique dépourvus de toute instrumentation.

Placé au niveau du système d'exploitation, eBPF comble deux lacunes précises :

- **Couverture horizontale des angles morts** : tant que les processus tournent sur le même hôte Linux — quels que soient le langage, la disponibilité du code source ou l'intégration d'un SDK — tout trafic passant par des appels système, des sockets réseau ou l'ordonnancement CPU peut être observé de manière homogène par un seul agent eBPF par hôte.
- **Descente verticale à travers les couches** : pour un même incident, on peut passer d'une latence HTTP applicative aux retransmissions TCP, aux délais en file d'ordonnancement du noyau, à la latence d'I/O disque et aux piles d'appels exactes des fonctions, comblant le fossé entre surveillance d'infrastructure et visibilité applicative.

En pratique, les équipes d'observabilité s'appuient sur eBPF dans trois grands domaines.

## Instrumentation sans code : signaux dorés, analyse de protocoles et traçage de base

La plupart des équipes découvrent l'observabilité eBPF par son approche sans code : déployer un DaemonSet sur chaque nœud et faire apparaître automatiquement les services actifs dans la télémétrie, sans modifier le code applicatif, sans ajouter d'options de démarrage ni redémarrer les processus.

Le mécanisme se déroule généralement en trois temps :

1. Attacher des sondes aux entrées/sorties de sockets noyau (comme `tcp_sendmsg` et `tcp_recvmsg`) ou aux frontières d'appels système pour capturer les flux d'octets et les horodatages entrant et sortant de chaque processus.
2. Reconnaître les protocoles applicatifs courants — HTTP/1.1, HTTP/2, gRPC, ainsi que les principaux protocoles de bases de données et de files de messages — pour extraire méthodes, routes, codes de statut, opérations SQL et latences, produisant automatiquement les métriques RED (*Rate, Errors, Duration*) et les cartes de dépendances entre services.
3. Traiter le trafic chiffré HTTPS/TLS. Au niveau du socket noyau, le trafic TLS est chiffré et illisible en HTTP. Pour l'observer, eBPF attache des sondes `uprobe` aux fonctions de lecture/écriture en clair des bibliothèques TLS (comme `SSL_write`/`SSL_read` d'OpenSSL ou les points d'entrée `crypto/tls` de Go), capturant les en-têtes protocolaires avant chiffrement et après déchiffrement — sans toucher aux certificats et sans proxy d'interception.

Pour le traçage distribué, les agents eBPF lisent les en-têtes entrants W3C `traceparent` et, selon les modèles d'exécution pris en charge, corrèlent ou propagent le contexte vers les appels sortants émis par le même thread ou la même goroutine afin d'assembler des traces inter-services de base. Même lorsqu'un cluster contient encore d'anciens services auxquels personne ne veut toucher, la cartographie des services cesse d'être un trou noir.

Cette approche a toutefois des limites naturelles. Elle observe ce qui entre et sort aux frontières protocolaires, pas les branchements internes du code, et ne peut pas lire les champs métier comme un identifiant de commande, un tenant, un canal de paiement ou un feature flag. Face à des pools de threads asynchrones complexes, des ordonnanceurs de coroutines ou des protocoles binaires sur mesure, la propagation de contexte peut aussi se rompre.

## Profilage continu et analyse au niveau du noyau

Si les métriques sans code répondent à « voir d'abord ses services », le profilage continu et l'analyse au niveau du noyau répondent à « pourquoi est-ce lent et quelle fonction précise est en cause ».

Le profilage traditionnel oblige souvent à se connecter en SSH sur une machine pour capturer un échantillon ponctuel, ou à activer un profileur spécifique au langage dont le surcoût est élevé et qui ne voit que la pile d'un seul runtime en espace utilisateur. Un profileur continu basé sur eBPF utilise les minuteries `perf_event` du noyau pour échantillonner à fréquence fixe (par exemple 19 Hz ou 99 Hz), enregistrer à la fois les piles d'appels noyau et espace utilisateur en cours d'exécution CPU dans une Map eBPF, les agréger puis les exporter périodiquement.

Cela apporte trois avantages concrets :

- **Collecte sur tout l'hôte avec piles multi-langages** : un seul agent couvre C/C++, Rust et Go aux côtés de Java, Python et Node.js (déroulés via les métadonnées de runtime), réunissant fonctions métier utilisateur, bibliothèques runtime, appels système et fonctions noyau dans un seul *flame graph*.
- **Un surcoût assez faible pour rester actif en production** : avec une fréquence d'échantillonnage maîtrisée et une agrégation dans le noyau, la consommation CPU supplémentaire sur l'hôte reste généralement autour de 1 %. Quand un incident survient, inutile d'attendre qu'il se reproduise pour capturer un profil : on consulte directement le flame graph de la fenêtre d'incident.
- **Relier les points chauds du code au contexte de requête** : les spécifications émergentes de profilage — dont le signal Profiles d'OpenTelemetry — associent des références `trace_id` et `span_id` aux trames échantillonnées. Depuis un Span lent, on descend directement pour voir si ces centaines de millisecondes ont été passées en sérialisation, en expressions régulières ou en contention de verrous.

Au-delà des flame graphs CPU, eBPF se révèle tout aussi utile pour le diagnostic de latence au niveau du noyau :

- **Réseau et pile protocolaire** : suivre retransmissions TCP, réinitialisations de connexion (RST), latence de handshake et temps de résolution DNS par Pod ou processus afin de distinguer un souci réseau d'une lenteur applicative.
- **Ordonnancement et blocage** : mesurer la latence en file d'exécution (*runqueue latency*) — le temps qu'un thread prêt attend avant d'obtenir du CPU — pour repérer aussitôt un bridage CPU de conteneur (*CFS throttling*) qui dégrade la latence de queue.
- **I/O et appels système** : mesurer la distribution de latence des lectures/écritures disque, verrous de fichiers et appels système précis pour isoler une gigue disque ou un blocage de vidage synchrone.

L'instrumentation applicative voit rarement ces signaux : le code sait seulement qu'un appel `write()` a bloqué 200 ms, pas s'il s'est figé sur un tampon noyau, une file réseau ou une contention CPU sur l'hôte.

## Comment il se répartit le travail avec OpenTelemetry et les wide events

Comme évoqué dans [Qu'est-ce qu'OpenTelemetry](/fr/posts/open-telemetry/), la communauté OTel a intégré eBPF directement dans son écosystème officiel de collecte selon deux axes principaux :

- **OpenTelemetry eBPF Instrumentation (OBI)** : capture depuis l'extérieur du processus les métriques et Spans de base pour HTTP, gRPC, bases de données et messagerie grâce à eBPF, en respectant les conventions sémantiques OTel et en exportant en OTLP vers un Collector.
- **OpenTelemetry eBPF Profiler** : un agent de profilage continu à l'échelle de l'hôte émettant le signal OTel Profiles, intégrant les flame graphs système et multi-langages dans le même pipeline de télémétrie.

Ensemble, ils font passer eBPF d'outil noyau isolé à couche de collecte à part entière d'OpenTelemetry — parlant les mêmes conventions sémantiques et empruntant OTLP vers le même Collector que la télémétrie issue des SDK.

Pour autant, eBPF ne remplace ni les SDK applicatifs ni les [wide events](/fr/posts/wide-events/). Ils opèrent à des niveaux différents et observent des faits complémentaires :

| Dimension | Collecte eBPF sans code | SDK applicatif / Wide events |
|---|---|---|
| Intégration | Déployé par hôte/nœud ; sans changement de code | Ajouté comme SDK ou agent ; livré avec le code |
| Couverture | Tous les processus de l'hôte, stacks polyglottes, binaires tiers, couche noyau | Services internes instrumentés et code métier |
| Signaux les plus forts | Réseau/TCP, appels système, métriques RED de base, profilage continu | Traces distribuées complètes, wide events haute cardinalité, métriques métier |
| Contexte métier | Minimal (ne voit ni tenant, ni commande, ni feature flags) | Complet ; toute dimension métier peut être attachée |
| Propagation de contexte | Repose sur l'analyse protocolaire et des heuristiques runtime ; fragile en asynchrone complexe | Propagation explicite dans l'application ; haute précision |
| Cas d'usage idéal | Lever rapidement les angles morts, diagnostic bas niveau et infrastructure | Débogage métier approfondi, mesure de SLO, observabilité sur mesure |

Une phrase résume le partage : **eBPF éclaire les fondations et les angles morts ; les SDK et les wide events expliquent la sémantique métier.** Les architectures matures superposent généralement les deux : les services métier critiques émettent des wide events structurés et des métriques de [SLO](/fr/posts/service-level-objectives/) précises via les SDK OTel, tandis qu'une couche eBPF à l'échelle du cluster couvre les services historiques non instrumentés, les passerelles et les proxys de base de données, tout en fournissant profilage continu et télémétrie réseau en permanence.

## Un exemple concret

Revenons au service de paiement. Imaginons que le chemin de paiement passe désormais par un proxy de sortie partagé en C++, maintenu par l'équipe d'infrastructure, chargé du TLS mutuel et du pool de connexions vers les canaux de paiement en aval. Ce proxy est livré sous forme de binaire sans le SDK OTel de l'équipe métier.

Un après-midi, la latence p95 de l'API de paiement bondit de 180 ms à 600 ms, déclenchant une alerte sur burn rate de SLO. L'équipe démarre avec la démarche présentée dans [Qu'est-ce que l'observabilité](/fr/posts/what-is-observability/) et les [wide events](/fr/posts/wide-events/) :

1. L'interrogation des wide events du service de paiement montre que la latence ajoutée se trouve dans `downstream.duration.ms` et touche plusieurs canaux de paiement plutôt qu'un seul.
2. En basculant sur les traces distribuées, le Span sortant du service de paiement s'étire sur 400 ms. Comme le proxy de sortie n'a pas d'instrumentation SDK, la trace s'arrête devant une boîte noire, alors que les canaux en aval affichent des temps de réponse normaux.
3. En passant sur la télémétrie eBPF de l'hôte, on observe plus de 300 ms de latence entre l'entrée des requêtes dans le proxy et leur sortie vers les canaux en aval, sans retransmission TCP ni perte de paquets notable sur le réseau.
4. Le flame graph du profilage continu eBPF sur la même fenêtre montre le processus du proxy consommant beaucoup de CPU dans les fonctions de handshake TLS d'OpenSSL, tandis que les métriques d'ordonnancement noyau indiquent que le conteneur subit un bridage CPU répété.
5. En croisant le flame graph avec les métriques de connexions du proxy, la cause apparaît : une erreur de configuration lors d'une rotation récente de certificats a cassé la réutilisation des connexions *keep-alive*, forçant un handshake TLS complet à chaque requête, saturant le quota CPU du conteneur proxy et ralentissant tous les canaux derrière lui.

Les wide events et les traces ont resserré l'enquête sur le saut vers le proxy ; les métriques protocolaires eBPF, la latence d'ordonnancement et les flame graphs continus ont ouvert cette boîte noire non instrumentée et pointé directement vers les handshakes TLS et le bridage CPU. Avec les deux couches reliées, la cause racine a été isolée en une seule passe, sans modifier le code du proxy ni deviner.

## Comment le mettre en œuvre

Pour introduire l'observabilité eBPF en production, un déploiement pragmatique suit ces étapes :

**1. Vérifier d'abord le socle noyau et environnement.** Les outils eBPF modernes (dont OBI et la plupart des collecteurs CO-RE) requièrent généralement Linux 5.8+ avec BTF activé (vérifiez la présence de `/sys/kernel/btf/vmlinux` sur vos hôtes). Les forcer sur des noyaux plus anciens mène souvent à des fonctionnalités manquantes et des contournements fragiles.

**2. Commencer par les services en angle mort et le profilage continu.** Ne vous pressez pas de retirer des SDK applicatifs qui fonctionnent bien. Les points d'entrée les plus rentables consistent à donner une visibilité de base aux passerelles non instrumentées, aux services historiques et aux charges polyglottes, ainsi qu'à déployer le profilage continu à faible surcoût sur les hôtes.

**3. Réutiliser votre pipeline OTel existant.** Choisissez des agents eBPF capables d'émettre en OTLP et de suivre les conventions sémantiques OTel afin que les données rejoignent votre Collector existant, enrichies d'attributs de Resource homogènes (cluster, nœud, namespace), plutôt que de créer un silo supplémentaire.

**4. Restreindre strictement les privilèges.** Charger des programmes eBPF exige des privilèges élevés. À partir de Linux 5.8+, préférez des capacités granulaires comme `CAP_BPF`, `CAP_PERFMON` et `CAP_NET_ADMIN` plutôt que des conteneurs en mode `privileged: true` complet, et contrôlez strictement la provenance des images et les validations de changement de l'agent.

**5. Surveiller le surcoût propre du collecteur.** Chaque exécution eBPF est rapide, mais attacher des sondes sur des chemins à très haute fréquence (comme chaque allocation mémoire ou une fonction noyau très chaude) ou remonter des événements bruts non agrégés vers l'espace utilisateur peut consommer un CPU non négligeable. Suivez en continu le CPU, la mémoire et les compteurs d'événements perdus de l'agent lui-même.

**6. Clarifier les attentes sur l'observabilité à deux niveaux.** Assurez-vous que les équipes connaissent la frontière : eBPF assure la couverture de base et le diagnostic bas niveau, tandis que les dimensions métier, les codes d'erreur métier et les définitions exactes de SLO restent du ressort de l'instrumentation applicative.

## Idées reçues courantes

- **« Avec eBPF, plus besoin d'écrire de code d'instrumentation. »** eBPF excelle sur les protocoles génériques, le réseau, les ressources et les piles d'appels, pas sur la sémantique métier. Savoir quel tenant, quelle promotion ou quelle règle de routage provoque des échecs de paiement exige toujours des wide events et des attributs personnalisés côté application.
- **« eBPF a un surcoût nul. »** Son surcoût est faible, pas nul. Plus la fréquence de déclenchement des sondes est élevée et plus l'analyse protocolaire ou le déroulement de pile en espace utilisateur est lourd, plus l'impact CPU et mémoire se voit. Les chemins très chauds exigent toujours une agrégation dans le noyau ou un échantillonnage.
- **« eBPF reconstitue automatiquement des traces complètes sur tous les microservices. »** Cela marche bien pour les appels synchrones HTTP/gRPC, mais à travers les pools de threads, boucles d'événements, files de messages asynchrones ou protocoles binaires propriétaires, la seule observation noyau ne peut pas préserver le contexte de bout en bout de manière fiable.
- **« N'importe quelle machine Linux peut faire tourner les outils eBPF modernes sans préparation. »** Les capacités d'eBPF dépendent étroitement de la version du noyau et de la configuration de la distribution (BTF, Ring Buffer, *helpers* disponibles). Si votre parc comporte encore des noyaux 4.x, validez la compatibilité avant déploiement.
- **« eBPF est un produit de surveillance ou un outil précis. »** eBPF est une capacité fondamentale intégrée au noyau Linux, pas un logiciel unique. Tout un écosystème d'outils réseau, sécurité et observabilité — y compris les collecteurs officiels OpenTelemetry — s'appuie dessus.
- **« Exécuter du code dans le noyau est forcément dangereux. »** Par rapport aux modules noyau classiques, les programmes eBPF subissent une vérification statique stricte par le vérificateur, offrant une frontière de sécurité nettement plus solide. Ils peuvent néanmoins inspecter des données à travers les processus d'un hôte : le cantonnement des capacités et le contrôle de la chaîne logicielle restent donc indispensables.

## En résumé

eBPF transforme le noyau Linux, autrefois fermé, en une couche d'observation programmable de manière sûre. Grâce aux hooks, au vérificateur, à la compilation JIT et aux Maps, les ingénieurs peuvent inspecter la pile réseau, les appels système, les protocoles applicatifs et les flame graphs multi-langages sans modifier ni le noyau ni le code applicatif. En observabilité, sa vraie valeur n'est pas de remplacer les SDK ou les wide events, mais de couvrir les angles morts polyglottes et boîtes noires, de rendre le profilage continu exploitable en permanence et de relier le dernier kilomètre entre métriques applicatives et comportement du noyau. Laissez eBPF couvrir les fondations, laissez l'instrumentation applicative porter la sémantique métier, et unifiez les deux dans un même pipeline avec OpenTelemetry.

## Pour aller plus loin

- [eBPF.io — What is eBPF?](https://ebpf.io/what-is-ebpf/)
- [Documentation du noyau Linux — BPF Documentation](https://docs.kernel.org/bpf/)
- [OpenTelemetry — eBPF Instrumentation (OBI)](https://opentelemetry.io/docs/zero-code/obi/)
- [OpenTelemetry eBPF Profiler (GitHub)](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)
- Brendan Gregg, *BPF Performance Tools: Linux System and Application Observability*
