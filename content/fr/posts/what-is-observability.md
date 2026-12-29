---
title: "Qu'est-ce que l'observabilité"
date: 2026-12-20T10:00:00+08:00
draft: false
translationKey: what-is-observability
summary: "L'observabilité vient de la théorie du contrôle ; dans les systèmes distribués, elle consiste à répondre à des questions imprévues à partir des signaux déjà disponibles. Cet article présente sa définition, ce qui la distingue de la surveillance traditionnelle et l'apport respectif des métriques, des journaux et des traces."
tags: [observability, basics, concept]
categories: [deep-dive]
---

## En une phrase

L'observabilité est ce qui vous permet de comprendre ce qui se passe à l'intérieur d'un système à partir des signaux qu'il émet.

## D'où vient le terme

L'observabilité n'est pas un néologisme inventé par l'industrie logicielle. En 1960, le mathématicien Rudolf E. Kalman a introduit cette notion en théorie du contrôle : elle mesure à quel point l'état interne d'un système peut être déduit de la mesure de ses sorties externes.

Prenons l'image d'un avion. L'altitude, la position des gaz et l'assiette sont des états internes ; les indications des instruments de bord sont des sorties externes. Si les instruments permettent de déduire que l'appareil s'approche du décrochage, le système est observable. Si un état ne produit aucune mesure exploitable, le pilote en est réduit à deviner.

Le concept a d'abord été élaboré pour des systèmes physiques comme les avions et les circuits électroniques. Il s'est imposé en logiciel parce que les systèmes distribués ont changé la donne : une requête traverse passerelle, authentification, services métier, cache, base de données et file de messages ; les instances apparaissent et disparaissent, la topologie évolue en continu, et les pannes résultent souvent d'une combinaison que personne n'avait encore rencontrée. Comme on ne peut pas regarder directement à l'intérieur, on lit les signaux qui en sortent. C'est la définition issue de la théorie du contrôle, appliquée au logiciel.

## La définition dans Observability Engineering

*Observability Engineering: Achieving Production Excellence* (Charity Majors, Liz Fong-Jones, George Crabtree, Shahrokh Moshiri) s'ouvre sur une formulation exigeante :

> L'observabilité pour les systèmes logiciels mesure à quel point vous pouvez comprendre et expliquer n'importe quel état dans lequel votre système peut se retrouver, aussi inédit ou étrange soit-il. Vous devez pouvoir déboguer cet état de manière comparative à travers toutes les dimensions des données d'état du système et leurs combinaisons, dans le cadre d'une investigation itérative ad hoc, sans avoir eu besoin de définir ou d'anticiper ces besoins de débogage à l'avance. Si vous pouvez comprendre n'importe quel état inédit ou étrange sans déployer de nouveau code, vous disposez de l'observabilité.

En la ramenant à l'essentiel, trois idées se dégagent :

- Le problème n'était pas anticipé ; vous n'êtes pas limité aux questions que vous aviez pensé à poser.
- Les données conservent suffisamment de contexte et d'étiquettes — utilisateur, version, région, instance, type d'erreur — pour recouper n'importe quelle combinaison.
- L'investigation est itérative : on part de la tendance globale, on isole le groupe anormal, on descend jusqu'à la requête précise, puis on examine le détail dans les journaux.

Un point est facile à perdre de vue : l'observabilité est une propriété du système, pas un produit que l'on achète. Disposer d'une plateforme ne rend pas le système observable ; ce qui compte, c'est que les données puissent être combinées librement et que l'équipe sache mener l'enquête.

## Surveillance et observabilité

Les deux notions sont souvent confondues, alors qu'elles forment deux niveaux complémentaires plutôt que concurrents.

La surveillance (monitoring) contrôle des règles définies à l'avance : taux de succès, seuil d'occupation disque, alerte dès qu'une limite est franchie. Elle répond à « le système est-il en bonne santé ? » et couvre ce que vous avez déjà choisi de surveiller. L'observabilité intervient face à ce que vous n'avez encore jamais vu, en remontant des signaux jusqu'à la cause — elle répond à « pourquoi s'est-il comporté ainsi ? ».

Un tableau de bord allume un voyant rouge quand une jauge dépasse un seuil ; l'observabilité est la trousse de diagnostic qui permet encore de reconstituer ce qui s'est passé lorsqu'un problème ne déclenche aucune jauge.

Les équipes matures s'appuient d'abord sur la surveillance pour tenir la ligne sur les risques connus, puis sur l'observabilité pour élucider les défaillances inconnues. Les deux réutilisent les mêmes signaux et les mêmes outils ; la différence tient à la méthode d'analyse et à l'étendue des problèmes couverts.

## Les trois signaux

Les « trois piliers » désignent les trois types de signaux fondamentaux :

- **Métriques** — des valeurs numériques au fil du temps : débit de requêtes, taux de succès, latence, utilisation CPU. Utiles pour les tendances, les alertes et les tableaux de bord, mais agrégées et pauvres en contexte.
- **Journaux (logs)** — des enregistrements d'événements discrets : quelle action a été effectuée, pour qui, avec quel résultat et à quel moment. Utiles pour reconstituer le détail, mais un journal isolé n'indique pas où se situe la requête dans son parcours.
- **Traces distribuées** — le chemin complet suivi par une requête à travers les services, découpé en Spans. Utiles pour repérer quel saut s'est bloqué ou quel service forme le goulot d'étranglement.

En pratique, ils s'enchaînent : les métriques cernent le groupe anormal, les traces verrouillent le service défaillant, et les journaux détaillent l'erreur précise. Les événements, le profilage continu et les captures mémoire constituent des signaux complémentaires.

Les trois piliers sont des formats de données, pas l'observabilité en soi. Collecter les trois ne fait que poser la ligne de départ ; ce sont le contexte préservé et la capacité à recouper librement les dimensions qui déterminent le niveau réel d'observabilité.

## Un exemple concret

Un après-midi, les échecs au paiement augmentent progressivement sans déclencher aucune alerte sur les tableaux de bord : le taux de succès global reste dans la norme, car seule une partie des utilisateurs est touchée.

Aucune vue prête à l'emploi ne correspond à ce cas, alors vous partez des signaux : vous découpez le taux d'échec par version, région et canal de paiement, et vous constatez que les erreurs se concentrent sur la nouvelle version et un canal donné ; vous extrayez quelques requêtes représentatives pour voir où le parcours ralentit ; enfin, vous lisez les journaux pour distinguer un dépassement de délai en aval d'un cas limite introduit par cette livraison.

Aucun tableau de bord n'avait été prévu pour ce scénario et aucune instrumentation n'a dû être ajoutée en urgence : les données existantes ont suffi à mener l'enquête. À l'inverse, si une dimension n'est pas étiquetée et qu'il faut instrumenter puis redéployer pour obtenir la réponse, c'est le signe d'une lacune dans votre observabilité actuelle.

## Idées reçues courantes

- Acheter des outils ne revient pas à acheter l'observabilité. Ce sont la richesse du contexte conservé, la conception des dimensions et les méthodes d'investigation qui font la différence.
- L'observabilité ne remplace ni les tests ni la conception d'architecture. Elle aide à comprendre le comportement en production, mais ne corrige ni des contrats absents ni des dépendances fragiles.
- La qualité des données borne la profondeur d'analyse : l'échantillonnage, la cardinalité des étiquettes, la structuration et la propagation de contexte limitent tous jusqu'où vous pouvez creuser.
- Posez d'abord un socle de surveillance avant d'explorer. Si les métriques et les alertes ne protègent pas les fondamentaux, l'équipe passe son temps à éteindre des incendies sans disposer du recul nécessaire pour enquêter en profondeur.

## En résumé

L'observabilité est issue de la théorie du contrôle : déduire l'état interne à partir des sorties externes. Dans les logiciels distribués, cela signifie élucider des problèmes imprévus à partir de signaux riches en dimensions et à haute cardinalité. La surveillance couvre les problèmes connus, tandis que l'observabilité permet d'enquêter sur des pannes inédites ; les deux se complètent. Les métriques, les journaux et les traces forment la base, mais ce qui fait la différence, c'est de pouvoir les recouper selon n'importe quelle dimension.

Les prochains articles aborderont la conception des métriques, la journalisation structurée, le traçage distribué et la propagation de contexte, l'instrumentation OpenTelemetry, ainsi que les SLO et l'alerting.

## Pour aller plus loin

- [Honeycomb — How Observability Differs from Traditional Monitoring](https://www.honeycomb.io/blog/observability-differs-traditional-monitoring)
