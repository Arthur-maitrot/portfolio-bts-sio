[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp1.html)

# RP1 — Postes clients Windows et Ubuntu

**Environnement :** VirtualBox · Windows 11 · Ubuntu · SSH

## Objectif

Préparer deux postes clients Windows et Linux pour les intégrer aux laboratoires suivants.

## Réalisation

Création des VM, installation des systèmes, configuration de l'accès réseau en mode pont. Installation du service OpenSSH sur Ubuntu.

## Tests et résultats

Les tests de connectivité et de résolution DNS réussissent. Le service SSH est actif côté Ubuntu. Les preuves existantes de la session distante sont contradictoires ; une authentification réussie reste à confirmer dans ce RP.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Contrôle du service OpenSSH

Après l’installation, j’ai vérifié l’état du service avec systemctl.

![Contrôle du service OpenSSH](../docs/assets/preuves/rp1/ssh-actif.webp)

*Le statut active (running) et enabled confirme que le service est démarré et configuré pour démarrer automatiquement.*

## Compétences mobilisées

Comprendre les rôles client/serveur, tester la connectivité et distinguer un service actif d'une authentification réussie.
