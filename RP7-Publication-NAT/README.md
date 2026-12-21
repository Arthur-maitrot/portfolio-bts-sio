[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp7.html)

# RP7 — Publication HTTPS par NAT

**Environnement :** pfSense · NAT · HTTPS

## Objectif

Préparer l'accès à un site HTTPS depuis le côté WAN de la maquette.

## Réalisation

Redirection de port TCP 443 sur pfSense vers le serveur Apache interne et règle WAN associée. Journalisation du flux afin de préparer le contrôle des accès. Les autres services doivent rester fermés.

## Tests et résultats

La configuration NAT et la règle WAN sont visibles. Le test de connexion depuis un autre poste WAN et la vérification des refus sur SSH/MariaDB restent à confirmer par une preuve ; la publication n'est pas considérée validée de bout en bout.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Règle de publication HTTPS

J’ai configuré dans pfSense une redirection de port sur l’interface WAN.

![Règle de publication HTTPS](../docs/assets/preuves/rp7/nat-https.webp)

*La ligne montre le port HTTPS 443 côté WAN et côté NAT. L’adresse du serveur est masquée. Cette capture démontre la configuration, pas la réussite d’un accès externe.*

## Compétences mobilisées

Comprendre la traduction de destination, limiter les services exposés et distinguer la configuration d'un test réussi.
