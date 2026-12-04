# Nagios Core – supervision des hôtes et services

## Présentation

Cet atelier met en pratique le déploiement d'une solution de supervision centralisée avec Nagios Core. Le serveur collecte et contrôle l'état de plusieurs hôtes Linux et Windows. Les contrôles sont réalisés à l'aide des Nagios Plugins et de l'agent NCPA.

## Environnement du laboratoire

- Serveur de supervision : Nagios Core 4.5.14
- Hôtes supervisés : un client Debian et un client Windows 11
- Agent de supervision : NCPA 3.5.1 (version visible sur l'interface Windows)
- Contrôles : disponibilité réseau, état des services et utilisation CPU
- Interface Web Nagios pour consulter les hôtes, les services et leurs états

Les captures montrent également l'environnement de laboratoire et les étapes de préparation. Les adresses IP ne sont reprises que lorsqu'elles sont utiles à la compréhension des tests.

---

## 1. Installation de Nagios Core

**Objectif :** installer Nagios Core depuis les sources, compiler le programme puis vérifier que la configuration est valide.

<table>
<tr>
<td width="50%"><img src="./screenshots/01_architecture_nagios.png" alt="Architecture du laboratoire Nagios" width="100%"><br><sub>Vue d'ensemble de l'architecture du laboratoire.</sub></td>
<td width="50%"><img src="./screenshots/04_compilation_nagios.png" alt="Compilation de Nagios Core" width="100%"><br><sub>Compilation de Nagios Core à partir des sources.</sub></td>
</tr>
<tr>
<td><img src="./screenshots/05_validation_configuration.png" alt="Validation de la configuration Nagios" width="100%"><br><sub>Contrôle de la configuration avant utilisation.</sub></td>
<td><img src="./screenshots/06_service_nagios_actif.png" alt="Service Nagios actif" width="100%"><br><sub>Vérification du service Nagios.</sub></td>
</tr>
</table>

## 2. Installation et vérification des plugins

Les Nagios Plugins fournissent les commandes utilisées par le moteur de supervision pour contrôler les ressources et les services. Un premier test est effectué avec le contrôle ICMP, puis avec le plugin dédié à NCPA.

<table>
<tr>
<td width="50%"><img src="./screenshots/08_plugins_nagios.png" alt="Nagios Plugins installés" width="100%"><br><sub>Présence des plugins Nagios.</sub></td>
<td width="50%"><img src="./screenshots/09_test_check_ping.png" alt="Test du plugin check_ping" width="100%"><br><sub>Test de connectivité avec le plugin <code>check_ping</code>.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="./screenshots/10_plugin_check_ncpa.png" alt="Plugin check_ncpa" width="100%"><br><sub>Préparation et vérification du plugin <code>check_ncpa.py</code> pour interroger l'agent NCPA.</sub></td>
</tr>
</table>

## 3. Déploiement de NCPA sur les hôtes

NCPA permet à Nagios de récupérer des informations sur les machines supervisées. L'agent est installé sur les environnements Windows et Debian. Son accès est protégé par un jeton d'authentification ; sa valeur est volontairement masquée dans les captures publiées.

<table>
<tr>
<td width="50%"><img src="./screenshots/11_configuration_token.png" alt="Configuration du jeton NCPA" width="100%"><br><sub>Configuration du jeton d'authentification NCPA (valeur masquée).</sub></td>
<td width="50%"><img src="./screenshots/12_commande_check_ncpa.png" alt="Test de la commande check_ncpa" width="100%"><br><sub>Exécution de <code>check_ncpa.py</code> pour contrôler une métrique CPU ; le résultat retourné est OK.</sub></td>
</tr>
<tr>
<td><img src="./screenshots/13_agent_ncpa_windows.png" alt="Interface NCPA Windows" width="100%"><br><sub>Interface de l'agent NCPA sur Windows.</sub></td>
<td><img src="./screenshots/14_agent_ncpa_debian.png" alt="Agent NCPA Debian" width="100%"><br><sub>Vérification de l'agent NCPA sur Debian.</sub></td>
</tr>
</table>

## 4. Déclaration des hôtes et des services

Les machines Windows et Debian sont déclarées dans la configuration Nagios. Les services à contrôler sont ensuite associés aux hôtes afin de suivre leur disponibilité et plusieurs indicateurs système.

<table>
<tr>
<td width="50%"><img src="./screenshots/15_configuration_hote_windows.png" alt="Configuration de l'hôte Windows" width="100%"><br><sub>Déclaration de l'hôte Windows dans Nagios.</sub></td>
<td width="50%"><img src="./screenshots/16_configuration_hote_debian.png" alt="Configuration de l'hôte Debian" width="100%"><br><sub>Déclaration de l'hôte Debian dans Nagios.</sub></td>
</tr>
<tr>
<td><img src="./screenshots/17_hotes_up.png" alt="Hôtes disponibles" width="100%"><br><sub>Vue des hôtes : les trois hôtes affichés sont à l'état UP.</sub></td>
<td><img src="./screenshots/18_services_ok.png" alt="Services en état OK" width="100%"><br><sub>Vue des services : les contrôles affichés sont à l'état OK.</sub></td>
</tr>
</table>

Les contrôles visibles couvrent notamment le ping, le CPU, la mémoire, l'espace disque, la charge système, les utilisateurs, les processus, HTTP et SSH.

## 5. Simulation d'une charge CPU et gestion des alertes

Un test de charge CPU est réalisé afin d'observer le changement d'état d'un service supervisé. Les captures illustrent le passage par un état d'alerte SOFT, puis HARD, avant le retour à l'état OK après la fin du test.

<table>
<tr>
<td width="50%"><img src="./screenshots/19_simulation_charge_cpu.png" alt="Simulation de charge CPU" width="100%"><br><sub>Simulation d'une charge CPU sur la machine testée.</sub></td>
<td width="50%"><img src="./screenshots/20_alerte_cpu_soft.png" alt="Alerte CPU SOFT" width="100%"><br><sub>Premier état d'alerte : SOFT.</sub></td>
</tr>
<tr>
<td><img src="./screenshots/21_alerte_cpu_hard.png" alt="Alerte CPU HARD" width="100%"><br><sub>Persistance du dépassement : passage à l'état HARD.</sub></td>
<td><img src="./screenshots/22_retour_service_ok.png" alt="Retour du service à OK" width="100%"><br><sub>Retour du service à l'état OK après la fin de la simulation.</sub></td>
</tr>
</table>

**Résultat :** le test permet de vérifier le suivi d'une métrique CPU et l'évolution de l'état du service lorsque le seuil configuré est dépassé, puis lorsque la situation revient à la normale.

---

## Compétences mises en pratique

- Installation et compilation de Nagios Core depuis les sources
- Installation et vérification des Nagios Plugins
- Déploiement et configuration de NCPA sur Windows et Debian
- Utilisation de `check_ping` et `check_ncpa.py`
- Déclaration d'hôtes et association de services
- Supervision de la disponibilité et de métriques système
- Lecture et interprétation des états UP, OK, SOFT et HARD
- Simulation d'un incident CPU et vérification du retour à la normale

## Sécurité

Les jetons d'authentification NCPA ne sont pas publiés dans ce dépôt. Les valeurs visibles dans les captures ont été masquées avant leur mise en ligne.
