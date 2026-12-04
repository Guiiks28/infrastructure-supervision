# Zabbix – supervision centralisée

## Objectif

Ces deux ateliers documentent la mise en place d'une supervision centralisée avec Zabbix : installation du serveur, préparation de la base de données, intégration d'un hôte Linux et vérification de la remontée des métriques et des alertes.

## Environnement

- Serveur Zabbix installé sur Debian
- Base de données MariaDB
- Agent Zabbix sur un hôte Linux distant
- Interface Web Zabbix pour l'administration et la visualisation

Les versions exactes, adresses IP et caractéristiques des machines seront précisées lorsqu'elles sont visibles dans les éléments de l'atelier. Aucun paramètre non vérifié n'est supposé ici.

## Atelier 1 – Installation du serveur

Étapes documentées :

1. Ajout du dépôt officiel Zabbix et installation des paquets nécessaires.
2. Installation et sécurisation de MariaDB.
3. Création de la base de données et de son utilisateur.
4. Import du schéma initial de Zabbix.
5. Configuration du serveur Zabbix et activation des services.
6. Configuration réseau et finalisation via l'assistant Web.
7. Vérification des prérequis PHP, connexion à la base et accès au tableau de bord.

Les captures correspondantes sont classées dans [atelier-1-installation](./screenshots/atelier-1-installation/).

## Atelier 2 – Déploiement d'un agent et supervision

Étapes documentées :

1. Vérification de l'adressage IP et de la connectivité entre les machines.
2. Installation et configuration de l'agent Zabbix.
3. Vérification du service agent et de l'accès au port TCP 10050.
4. Association d'un modèle Linux à l'hôte supervisé.
5. Contrôle de la remontée des métriques et consultation du tableau de bord.
6. Mise en évidence des déclencheurs liés à l'indisponibilité de l'agent et à l'utilisation CPU/mémoire.
7. Arrêt de l'agent pour provoquer et observer une alerte d'indisponibilité.

Les captures correspondantes sont classées dans [atelier-2-agent-supervision](./screenshots/atelier-2-agent-supervision/).

## Arborescence

```text
zabbix/
├── README.md
└── screenshots/
    ├── atelier-1-installation/
    └── atelier-2-agent-supervision/
```

## Points de contrôle

- Le serveur et ses services sont opérationnels.
- L'interface Web termine l'assistant d'installation et affiche le tableau de bord.
- L'hôte distant est intégré et ses métriques sont visibles.
- L'arrêt de l'agent permet d'observer le mécanisme de détection d'indisponibilité.

## Sécurité

Les captures destinées à être publiées doivent être relues afin de vérifier qu'elles ne révèlent aucun mot de passe, secret, jeton ou donnée personnelle. Les fichiers de configuration éventuellement ajoutés au dépôt devront être expurgés de ces informations.
