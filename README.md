# Infrastructure de supervision informatique

## Présentation

Ce dépôt rassemble trois ateliers pratiques de déploiement et d'exploitation de solutions de supervision. Il documente les architectures mises en place, les configurations réalisées, les contrôles effectués et les résultats observés.

L'objectif est de comparer trois approches complémentaires pour surveiller des systèmes, collecter des métriques, détecter des incidents et exploiter les informations remontées.

## Solutions documentées

| Solution | Approche | Contenu |
|---|---|---|
| [Zabbix](./zabbix/README.md) | Supervision centralisée | Serveur, base MariaDB, agents, hôtes, métriques et déclencheurs |
| [Nagios Core](./nagios/README.md) | Contrôle des hôtes et services | Compilation, plugins, NCPA, supervision Linux/Windows et alertes |
| [Prometheus & Grafana](./prometheus-grafana/README.md) | Collecte et visualisation de métriques | Exporters, PromQL, règles d'alerte, prédiction et tableaux de bord |

## Environnement de laboratoire

- Virtualisation : Proxmox VE
- Conteneurs : LXC
- Systèmes : Debian Linux et Windows
- Solutions : Zabbix, Nagios Core, Prometheus et Grafana

Les versions, adresses IP et paramètres détaillés sont présentés dans les dossiers de chaque atelier, à partir des configurations réellement utilisées.

## Comparaison des solutions

Les trois outils répondent au même besoin général — surveiller une infrastructure et détecter les anomalies — mais leur fonctionnement et leur manière de présenter les informations diffèrent.

| Critère | Zabbix | Nagios Core | Prometheus & Grafana |
|---|---|---|---|
| Principe | Plateforme de supervision intégrée | Vérification de l'état des hôtes et des services | Collecte de séries temporelles et visualisation |
| Collecte | Agents Zabbix et contrôles associés | Plugins et contrôles, notamment via NCPA dans cet atelier | Exporters exposant des métriques, récupérées par Prometheus |
| Configuration | Hôtes, modèles, éléments de données et déclencheurs | Définition des hôtes, services, commandes et contrôles | Cibles et règles dans Prometheus ; requêtes PromQL et tableaux de bord dans Grafana |
| Détection des incidents | Déclencheurs et événements | Résultats des contrôles et états SOFT/HARD | Règles d'alerte avec états PENDING/FIRING |
| Visualisation | Interface et tableaux de bord intégrés | Interface centrée sur l'état des hôtes et services | Tableaux de bord Grafana construits à partir des requêtes |
| Point fort observé dans l'atelier | Regroupe collecte, configuration, alertes et visualisation dans une même plateforme | Approche directe pour contrôler la disponibilité et l'état de services | Analyse fine des métriques, requêtes PromQL et visualisations personnalisables |

### À retenir

- **Zabbix** propose une solution intégrée, adaptée à une supervision centralisée avec agents, modèles et déclencheurs.
- **Nagios Core** repose sur des contrôles ciblés exécutés par des plugins. Il permet de suivre clairement l'état des hôtes et des services.
- **Prometheus et Grafana** associent une collecte de métriques orientée séries temporelles à un outil puissant de requêtage et de visualisation. Prometheus gère également les règles d'alerte ; Grafana permet de construire les tableaux de bord.

Il n'y a pas de solution universellement meilleure : le choix dépend du type de supervision recherché, du niveau de personnalisation attendu et des compétences disponibles pour administrer la plateforme.

## Compétences mises en pratique

- Déploiement et configuration de services de supervision sous Linux.
- Intégration d'hôtes Linux et Windows.
- Configuration d'agents, d'exporters, de plugins et de contrôles réseau.
- Création de métriques, de contrôles et de règles d'alerte.
- Analyse des états et simulation de situations d'incident.
- Construction et exploitation de tableaux de bord.

