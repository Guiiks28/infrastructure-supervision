# Prometheus & Grafana — supervision d'infrastructure

## Objectif

Mettre en place une chaîne de supervision permettant de collecter les métriques d'un environnement Linux, de les interroger avec PromQL, de suivre l'évolution des ressources et de visualiser les indicateurs dans Grafana.

Ce TP couvre également la mise en place et le test de règles d'alerte liées à l'espace disque.

## Environnement et architecture

L'environnement de laboratoire s'appuie sur une infrastructure virtualisée sous Proxmox. Les captures présentent le serveur de métriques, les machines supervisées et les composants de collecte.

![Architecture du laboratoire sous Proxmox](screenshots/01_architecture_proxmox.png)

| Composant | Rôle |
|---|---|
| Proxmox VE | Hébergement des machines virtuelles du laboratoire |
| Prometheus | Collecte et stockage des séries temporelles |
| Node Exporter | Exposition des métriques système des machines Linux |
| Grafana | Exploitation et visualisation des métriques |

Les captures d'identification des serveurs et des exporters permettent de retrouver les éléments de l'environnement :

![Serveur de métriques](screenshots/02_srv_metriques.png)

![Serveur cible 1](screenshots/03_srv_cible_01.png)

![Serveur cible 2](screenshots/04_srv_cible_02.png)

## Déploiement et collecte

Travaux réalisés :

- Préparation des serveurs et de l'environnement de supervision.
- Mise en place de Prometheus et des exporters.
- Vérification du fonctionnement des exporters et de leur endpoint de métriques.
- Configuration des cibles de collecte dans Prometheus.
- Validation de la configuration et contrôle de l'état des targets.

### Exporters et métriques exposées

![Exporter actif sur la cible 1](screenshots/06_exporter_actif_cible_01.png)

![Exporter actif sur la cible 2](screenshots/07_exporter_actif_cible_02.png)

![Endpoint de métriques](screenshots/08_endpoint_metrics.png)

### Service et configuration Prometheus

![Service Prometheus](screenshots/09_service_prometheus.png)

![Configuration Prometheus](screenshots/10_configuration_prometheus.png)

![Validation de la configuration](screenshots/11_validation_configuration.png)

![État des targets](screenshots/12_targets_up.png)

## Exploitation des métriques avec PromQL

Utilisation de PromQL pour interroger les données remontées par Prometheus et suivre plusieurs indicateurs :

- Disponibilité des cibles.
- Utilisation de la mémoire.
- Utilisation CPU.
- Disponibilité des machines supervisées.

![Requête PromQL — disponibilité](screenshots/13_promql_disponibilite.png)

![Requête PromQL — mémoire](screenshots/14_promql_memoire.png)

![Requête PromQL — mémoire en pourcentage](screenshots/15_promql_memoire_pourcentage.png)

![Requête PromQL — CPU](screenshots/16_promql_cpu.png)

![Requête PromQL — parc disponible](screenshots/17_promql_parc_disponible.png)

## Suivi de l'espace disque et anticipation de saturation

Mise en pratique autour de l'évolution de l'espace disque :

- Utilisation d'un script de remplissage pour générer une évolution de l'occupation.
- Observation de l'évolution de l'espace disque dans le temps.
- Exploitation des données pour estimer une tendance et étudier une éventuelle saturation.

![Script de remplissage](screenshots/18_script_remplissage.png)

![Évolution de l'espace disque](screenshots/19_evolution_espace_disque.png)

![Prédiction de saturation](screenshots/20_prediction_saturation.png)

![Estimation de saturation](screenshots/21_estimation_saturation.png)

## Règles d'alerte

Création et vérification de règles de surveillance liées à l'espace disque. Les captures montrent la configuration des règles, leur validation et le cycle de vie d'une alerte :

- **PENDING** : la condition d'alerte est détectée et la période d'attente est en cours.
- **FIRING** : la condition est maintenue et l'alerte devient active.
- **Résolution** : la condition n'étant plus remplie, l'alerte revient à l'état résolu.

![Règle d'alerte disque](screenshots/22_regle_alerte_disque.png)

![Configuration des règles](screenshots/23_configuration_regles.png)

![Validation des règles](screenshots/24_validation_regles.png)

![Alerte en attente — PENDING](screenshots/26_alerte_pending.png)

![Alerte active — FIRING](screenshots/27_alerte_firing.png)

![Résolution de l'alerte](screenshots/28_resolution_alerte.png)

## Visualisation avec Grafana

Installation et démarrage du service Grafana, ajout de Prometheus comme source de données, vérification de la connexion puis exploitation des métriques dans des tableaux de bord.

![Service Grafana](screenshots/29_service_grafana.png)

![Source de données Prometheus](screenshots/30_datasource_prometheus.png)

![Test de la source de données](screenshots/31_test_datasource.png)

### Tableaux de bord

Un tableau de bord Node Exporter permet de visualiser les principales métriques système. Un second tableau de bord personnalisé regroupe les indicateurs choisis pendant le TP.

![Dashboard Node Exporter](screenshots/32_dashboard_node_exporter.png)

![Dashboard personnalisé](screenshots/33_dashboard_personnalise.png)

## Compétences mobilisées

- Déploiement et configuration de Prometheus.
- Mise en place d'exporters et contrôle des endpoints de métriques.
- Déclaration et validation de cibles de supervision.
- Requêtes de consultation et d'analyse avec PromQL.
- Suivi des ressources système et étude de tendance sur l'espace disque.
- Création et vérification de règles d'alerte.
- Intégration de Prometheus dans Grafana et création de tableaux de bord.

## Captures

Les 31 captures d'écran associées à ce TP sont disponibles dans le dossier screenshots/.
