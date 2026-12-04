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

Les versions, adresses IP et paramètres détaillés seront précisés dans chaque dossier à partir des configurations réellement utilisées pendant les ateliers.

## Comparaison

Une comparaison des trois solutions sera ajoutée une fois les ateliers documentés, en distinguant leurs mécanismes de collecte, leurs modèles de configuration, leurs possibilités d'alerte et leurs usages.
