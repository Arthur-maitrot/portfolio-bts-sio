[← Tous les projets](../README.md)

# RP6 — Services web et HTTPS

**Environnement :** Apache · PHP · MariaDB · TLS

## Objectif

Mettre en place un service web dynamique et une connexion chiffrée.

## Réalisation

Installation d'Apache, PHP et MariaDB sur Debian. Création d'une table d'inventaire, d'un compte applicatif limité à la lecture et d'une page dynamique. Limitation de l'écoute de MariaDB à la boucle locale. Création d'une CA de laboratoire et redirection HTTP vers HTTPS.

## Tests et résultats

Trois lignes d'inventaire s'affichent en local ; l'écoute MariaDB est limitée à la machine. Le client obtient une redirection HTTP 301 vers HTTPS. Le chargement HTTPS par nom est illustré au RP8.

## Compétences mobilisées

Déployer des services web, limiter les privilèges SQL et comprendre les certificats et les redirections.
