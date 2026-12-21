[← Tous les projets](../README.md)

# RP7 — Publication HTTPS par NAT

**Environnement :** pfSense · NAT · HTTPS

## Objectif

Préparer l'accès à un site HTTPS depuis le côté WAN de la maquette.

## Réalisation

Redirection de port TCP 443 sur pfSense vers le serveur Apache interne et règle WAN associée. Journalisation du flux afin de préparer le contrôle des accès. Les autres services doivent rester fermés.

## Tests et résultats

La configuration NAT et la règle WAN sont visibles. Le test de connexion depuis un autre poste WAN et la vérification des refus sur SSH/MariaDB restent à confirmer par une preuve ; la publication n'est pas considérée validée de bout en bout.

## Compétences mobilisées

Comprendre la traduction de destination, limiter les services exposés et distinguer la configuration d'un test réussi.
