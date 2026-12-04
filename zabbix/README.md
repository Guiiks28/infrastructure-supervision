# Zabbix – supervision centralisée

## Présentation

Ces deux ateliers mettent en pratique le déploiement d'une supervision centralisée avec Zabbix. Le premier couvre l'installation du serveur et la préparation de sa base de données. Le second ajoute un agent Linux distant afin de superviser un hôte, collecter ses métriques et détecter des incidents.

## Environnement du laboratoire

- Serveur Zabbix installé sur Debian
- Base de données MariaDB
- Agent Zabbix installé sur un hôte Linux distant
- Interface Web Zabbix pour l'administration et la visualisation

Les versions exactes, adresses IP et caractéristiques des machines ne sont pas indiquées ici lorsqu'elles ne sont pas nécessaires à la compréhension des manipulations.

---

## Atelier 1 – Installation du serveur Zabbix

**Objectif :** installer le serveur Zabbix, préparer MariaDB, importer le schéma, configurer les services et finaliser l'installation depuis l'interface Web.

### 1. Dépôt Zabbix et installation des composants

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-1-installation/01-1_installation_depot_zabbix.png" alt="Ajout du dépôt Zabbix – étape 1" width="100%"><br><sub>Ajout du dépôt Zabbix – étape 1</sub></td>
<td width="50%"><img src="./screenshots/atelier-1-installation/01-2_installation_depot_zabbix.png" alt="Ajout du dépôt Zabbix – étape 2" width="100%"><br><sub>Ajout du dépôt Zabbix – étape 2</sub></td>
</tr>
<tr>
<td><img src="./screenshots/atelier-1-installation/01-3_installation_depot_zabbix.png" alt="Ajout du dépôt Zabbix – étape 3" width="100%"><br><sub>Ajout du dépôt Zabbix – étape 3</sub></td>
<td><img src="./screenshots/atelier-1-installation/02_installation_mariadb.png" alt="Installation de MariaDB" width="100%"><br><sub>Installation de MariaDB</sub></td>
</tr>
</table>

### 2. Préparation de la base de données

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-1-installation/03_securisation_mariadb.png" alt="Sécurisation de MariaDB" width="100%"><br><sub>Sécurisation de MariaDB</sub></td>
<td width="50%"><img src="./screenshots/atelier-1-installation/03_creation_base_donnees_zabbix.png" alt="Création de la base Zabbix" width="100%"><br><sub>Création de la base Zabbix</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-1-installation/04_import_schema_zabbix.png" alt="Import du schéma Zabbix" width="100%"><br><sub>Import du schéma initial de Zabbix</sub></td>
</tr>
</table>

### 3. Configuration du serveur et activation des services

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-1-installation/05_configuration_serveur_zabbix.png" alt="Configuration du serveur Zabbix" width="100%"><br><sub>Configuration du serveur Zabbix</sub></td>
<td width="50%"><img src="./screenshots/atelier-1-installation/06_services_zabbix_actifs.png" alt="Services Zabbix actifs" width="100%"><br><sub>Vérification des services actifs</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-1-installation/07_configuration_ip_serveur.png" alt="Configuration IP du serveur" width="100%"><br><sub>Configuration IP du serveur</sub></td>
</tr>
</table>

### 4. Finalisation via l'interface Web

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-1-installation/08_assistant_installation_zabbix.png" alt="Assistant d'installation Zabbix" width="100%"><br><sub>Assistant d'installation Web</sub></td>
<td width="50%"><img src="./screenshots/atelier-1-installation/09_verification_prerequis_php.png" alt="Vérification des prérequis PHP" width="100%"><br><sub>Vérification des prérequis PHP</sub></td>
</tr>
<tr>
<td><img src="./screenshots/atelier-1-installation/10_connexion_base_donnees.png" alt="Connexion à la base de données" width="100%"><br><sub>Paramètres de connexion à la base</sub></td>
<td><img src="./screenshots/atelier-1-installation/11_resume_installation_zabbix.png" alt="Résumé de l'installation Zabbix" width="100%"><br><sub>Récapitulatif de l'installation</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-1-installation/12_dashboard_global_zabbix.png" alt="Tableau de bord global Zabbix" width="100%"><br><sub>Tableau de bord global Zabbix après installation</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-1-installation/13_liste_hotes_zabbix.png" alt="Liste des hôtes Zabbix" width="100%"><br><sub>Liste des hôtes dans l'interface Zabbix</sub></td>
</tr>
</table>

**Résultat :** le serveur Zabbix est installé, ses services sont actifs et l'interface Web est accessible.

[Consulter le dossier des captures de l'atelier 1](./screenshots/atelier-1-installation/)

---

## Atelier 2 – Déploiement d'un agent et supervision d'un hôte Linux

**Objectif :** connecter un hôte Linux distant au serveur Zabbix, vérifier la remontée des métriques et tester la détection d'incidents.

### 1. Connectivité et installation de l'agent

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/02_client_ip.png" alt="Adressage IP du client Linux" width="100%"><br><sub>Adressage IP du client</sub></td>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/03_connectivite_reseau.png" alt="Connectivité réseau" width="100%"><br><sub>Vérification de la connectivité réseau</sub></td>
</tr>
<tr>
<td><img src="./screenshots/atelier-2-agent-supervision/04_installation_agent.png" alt="Installation de l'agent Zabbix" width="100%"><br><sub>Installation de l'agent Zabbix</sub></td>
<td><img src="./screenshots/atelier-2-agent-supervision/05_configuration_agent.png" alt="Configuration de l'agent Zabbix" width="100%"><br><sub>Configuration de l'agent</sub></td>
</tr>
<tr>
<td><img src="./screenshots/atelier-2-agent-supervision/06_service_agent_actif.png" alt="Service agent actif" width="100%"><br><sub>Vérification du service agent</sub></td>
<td><img src="./screenshots/atelier-2-agent-supervision/07_port_10050.png" alt="Port TCP 10050" width="100%"><br><sub>Vérification du port TCP 10050</sub></td>
</tr>
</table>

### 2. Intégration de l'hôte et collecte des métriques

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/08_template_linux.png" alt="Modèle Linux associé à l'hôte" width="100%"><br><sub>Association d'un modèle Linux à l'hôte</sub></td>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/11_remontee_metriques.png" alt="Remontée des métriques" width="100%"><br><sub>Vérification de la remontée des métriques</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-2-agent-supervision/12_dashboard_supervision.png" alt="Tableau de bord de supervision" width="100%"><br><sub>Tableau de bord de supervision</sub></td>
</tr>
</table>

### 3. Déclencheurs et test d'indisponibilité

<table>
<tr>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/15_trigger_agent_offline.png" alt="Déclencheur agent indisponible" width="100%"><br><sub>Déclencheur d'indisponibilité de l'agent</sub></td>
<td width="50%"><img src="./screenshots/atelier-2-agent-supervision/16_trigger_cpu.png" alt="Déclencheur CPU" width="100%"><br><sub>Déclencheur lié à l'utilisation CPU</sub></td>
</tr>
<tr>
<td><img src="./screenshots/atelier-2-agent-supervision/16_trigger_cpu_memoire.png" alt="Déclencheurs CPU et mémoire" width="100%"><br><sub>Déclencheurs CPU et mémoire</sub></td>
<td><img src="./screenshots/atelier-2-agent-supervision/18_arret_agent.png" alt="Arrêt de l'agent" width="100%"><br><sub>Arrêt de l'agent pour simuler une indisponibilité</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/atelier-2-agent-supervision/19_alerte_agent_offline.png" alt="Alerte agent indisponible" width="100%"><br><sub>Alerte générée après l'arrêt de l'agent</sub></td>
</tr>
</table>

**Résultat :** l'hôte Linux est intégré à la supervision, ses métriques remontent dans Zabbix et l'arrêt de l'agent permet de constater la détection d'une indisponibilité.

[Consulter le dossier des captures de l'atelier 2](./screenshots/atelier-2-agent-supervision/)

---

## Compétences mises en pratique

- Déploiement d'un serveur de supervision sous Linux
- Installation et sécurisation d'une base MariaDB
- Configuration de services et vérification de leur état
- Installation et paramétrage d'un agent Zabbix
- Intégration d'un hôte Linux et association d'un modèle
- Contrôle de la collecte des métriques
- Configuration et observation de déclencheurs
- Test d'incident et vérification de la remontée d'une alerte

## Sécurité

Les captures publiées doivent être exemptes de mots de passe, secrets, jetons et données personnelles. Les éventuels fichiers de configuration ajoutés au dépôt doivent être expurgés de ces informations.
