# Prometheus & Grafana — supervision d'infrastructure

## Objectif

Mettre en place une chaîne de supervision permettant de collecter les métriques d'un environnement Linux, de les interroger avec PromQL, de suivre l'évolution des ressources et de visualiser les indicateurs dans Grafana.

Ce TP couvre également la mise en place et le test de règles d'alerte liées à l'espace disque.

## Environnement et architecture

L'environnement de laboratoire s'appuie sur une infrastructure virtualisée sous Proxmox. Les captures documentent les serveurs utilisés et leur rôle dans la chaîne de supervision.

![Architecture du laboratoire sous Proxmox](screenshots/01_architecture_proxmox.png)

*Cette vue situe les machines virtuelles dans l'environnement Proxmox et présente l'architecture générale du laboratoire.*

| Composant | Rôle |
|---|---|
| Proxmox VE | Hébergement des machines virtuelles du laboratoire |
| Prometheus | Collecte et stockage des séries temporelles |
| Node Exporter | Exposition des métriques système des machines Linux |
| Grafana | Exploitation et visualisation des métriques |

![Serveur de métriques](screenshots/02_srv_metriques.png)

*Identification de la machine dédiée à la supervision et à l'exécution de Prometheus.*

![Serveur cible 1](screenshots/03_srv_cible_01.png)

*Identification de la première machine Linux dont les métriques doivent être collectées.*

![Serveur cible 2](screenshots/04_srv_cible_02.png)

*Identification de la seconde machine supervisée, permettant de suivre plusieurs hôtes depuis la même plateforme.*

## Déploiement et collecte

Travaux réalisés :

- Préparation des serveurs et de l'environnement de supervision.
- Mise en place de Prometheus et des exporters.
- Vérification du fonctionnement des exporters et de leur endpoint de métriques.
- Configuration des cibles de collecte dans Prometheus.
- Validation de la configuration et contrôle de l'état des targets.

### Exporters et métriques exposées

![Exporter actif sur la cible 1](screenshots/06_exporter_actif_cible_01.png)

*Vérification de la présence et du fonctionnement de Node Exporter sur la première machine cible.*

![Exporter actif sur la cible 2](screenshots/07_exporter_actif_cible_02.png)

*Même contrôle sur la seconde machine afin de confirmer que les deux hôtes exposent leurs métriques.*

![Endpoint de métriques](screenshots/08_endpoint_metrics.png)

*Consultation de l'endpoint HTTP de l'exporter : les métriques système sont exposées dans un format exploitable par Prometheus.*

### Service et configuration Prometheus

![Service Prometheus](screenshots/09_service_prometheus.png)

*Contrôle de l'état du service Prometheus sur le serveur de supervision.*

![Configuration Prometheus](screenshots/10_configuration_prometheus.png)

*Présentation du fichier de configuration, notamment des paramètres de collecte et des cibles déclarées.*

![Validation de la configuration](screenshots/11_validation_configuration.png)

*Vérification syntaxique de la configuration avant ou après son application, afin de détecter les erreurs de paramétrage.*

![État des targets](screenshots/12_targets_up.png)

*Contrôle depuis l'interface Prometheus : les targets déclarées sont visibles et leur état de collecte peut être vérifié.*

## Exploitation des métriques avec PromQL

Utilisation de PromQL pour interroger les données remontées par Prometheus et suivre plusieurs indicateurs.

![Requête PromQL — disponibilité](screenshots/13_promql_disponibilite.png)

*Interrogation de l'état des cibles pour contrôler leur disponibilité.*

![Requête PromQL — mémoire](screenshots/14_promql_memoire.png)

*Consultation des métriques relatives à l'utilisation de la mémoire.*

![Requête PromQL — mémoire en pourcentage](screenshots/15_promql_memoire_pourcentage.png)

*Exploitation d'une expression PromQL pour obtenir une lecture de la mémoire sous forme de pourcentage, plus facile à interpréter.*

![Requête PromQL — CPU](screenshots/16_promql_cpu.png)

*Interrogation des métriques CPU afin d'observer l'activité processeur des machines supervisées.*

![Requête PromQL — parc disponible](screenshots/17_promql_parc_disponible.png)

*Vue synthétique de la disponibilité du parc supervisé à partir des données remontées par Prometheus.*

## Suivi de l'espace disque et anticipation de saturation

Mise en pratique autour de l'évolution de l'espace disque :

- Utilisation d'un script de remplissage pour générer une évolution de l'occupation.
- Observation de l'évolution de l'espace disque dans le temps.
- Exploitation des données pour estimer une tendance et étudier une éventuelle saturation.

![Script de remplissage](screenshots/18_script_remplissage.png)

*Présentation du script utilisé pour générer une augmentation contrôlée de l'occupation disque dans le cadre du test.*

![Évolution de l'espace disque](screenshots/19_evolution_espace_disque.png)

*Observation de l'évolution de l'espace disque à partir des métriques collectées pendant la simulation.*

![Prédiction de saturation](screenshots/20_prediction_saturation.png)

*Utilisation d'une requête PromQL de prédiction pour estimer une évolution future de l'espace disponible.*

![Estimation de saturation](screenshots/21_estimation_saturation.png)

*Lecture du résultat de l'estimation afin d'évaluer le risque de saturation à partir de la tendance observée.*

## Règles d'alerte

Création et vérification de règles de surveillance liées à l'espace disque. Les captures documentent la configuration, la validation et le cycle de vie d'une alerte :

- **PENDING** : la condition d'alerte est détectée et la période d'attente est en cours.
- **FIRING** : la condition est maintenue et l'alerte devient active.
- **Résolution** : la condition n'étant plus remplie, l'alerte revient à l'état résolu.

![Règle d'alerte disque](screenshots/22_regle_alerte_disque.png)

*Définition de la condition de surveillance destinée à détecter une occupation disque dépassant le seuil retenu.*

![Configuration des règles](screenshots/23_configuration_regles.png)

*Configuration des règles d'alerte et de leurs paramètres, dont la condition et la durée éventuelle avant déclenchement.*

![Validation des règles](screenshots/24_validation_regles.png)

*Contrôle de la prise en compte des règles par Prometheus.*

![Alerte en attente — PENDING](screenshots/26_alerte_pending.png)

*L'alerte passe à l'état PENDING : la condition est détectée, mais la période de confirmation n'est pas encore terminée.*

![Alerte active — FIRING](screenshots/27_alerte_firing.png)

*L'alerte passe à l'état FIRING : la condition est restée vraie suffisamment longtemps et l'alerte est active.*

![Résolution de l'alerte](screenshots/28_resolution_alerte.png)

*Après retour à une situation conforme, l'alerte est résolue. Cette étape vérifie aussi le retour à la normale après le test.*

## Visualisation avec Grafana

Installation et démarrage du service Grafana, ajout de Prometheus comme source de données, vérification de la connexion puis exploitation des métriques dans des tableaux de bord.

![Service Grafana](screenshots/29_service_grafana.png)

*Contrôle de l'état du service Grafana après son installation.*

![Source de données Prometheus](screenshots/30_datasource_prometheus.png)

*Déclaration de Prometheus comme source de données dans Grafana pour permettre l'interrogation des métriques.*

![Test de la source de données](screenshots/31_test_datasource.png)

*Vérification de la connexion entre Grafana et Prometheus.*

### Tableaux de bord

![Dashboard Node Exporter](screenshots/32_dashboard_node_exporter.png)

*Exemple de tableau de bord basé sur Node Exporter pour visualiser les principales métriques système.*

![Dashboard personnalisé](screenshots/33_dashboard_personnalise.png)

*Tableau de bord construit et personnalisé pendant le TP pour regrouper les indicateurs sélectionnés et faciliter leur lecture.*

## Compétences mobilisées

- Déploiement et configuration de Prometheus.
- Mise en place d'exporters et contrôle des endpoints de métriques.
- Déclaration et validation de cibles de supervision.
- Requêtes de consultation et d'analyse avec PromQL.
- Suivi des ressources système et étude de tendance sur l'espace disque.
- Création et vérification de règles d'alerte.
- Intégration de Prometheus dans Grafana et création de tableaux de bord.

## Captures

Les 31 captures d'écran associées à ce TP sont disponibles dans le dossier [screenshots](screenshots/). Chaque capture est accompagnée d'une explication indiquant ce qu'elle démontre dans le déroulement du laboratoire.
