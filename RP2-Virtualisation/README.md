[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp2.html)

# RP2 — Virtualisation de deux serveurs

**Environnement :** VirtualBox · Windows Server 2025 · Debian 13

## Objectif

Disposer de deux serveurs virtuels réutilisables dans les projets suivants.

## Réalisation

Dimensionnement des ressources, création des VM Debian et Windows Server, préparation des disques et montage des ISO. Configuration réseau en NAT individuel et instantané de référence Windows.

## Tests et résultats

Windows Server répond aux tests réseau. Le serveur Debian installé est réutilisé dans les travaux suivants. L'instantané Windows est documenté.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Instantané du serveur Windows

Une fois le serveur configuré, j’ai créé un point de restauration dans VirtualBox.

![Instantané du serveur Windows](../docs/assets/preuves/rp2/instantane.webp)

*Le snapshot « Windows server Ready » apparaît dans l’historique : il matérialise un état de référence réutilisable.*

## Compétences mobilisées

Dimensionner une VM, installer un système serveur, vérifier le réseau et préparer une restauration par instantané.
