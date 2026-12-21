[← Tous les projets](../README.md)

# RP5 — Segmentation et filtrage réseau

**Environnement :** pfSense · LAN · SERVEURS · SSH

## Objectif

Isoler les serveurs et contrôler les communications entre les zones.

## Réalisation

Création du segment SERVEURS distinct du LAN. Déplacement du serveur Debian et configuration d'une matrice de flux. Autorisations ICMP et SSH ciblées, blocage du trafic SERVEURS vers LAN et journalisation. Test de l'ordre des règles.

## Tests et résultats

La session SSH depuis le LAN réussit après segmentation. Le ping depuis SERVEURS vers LAN échoue. SSH expire lorsque la règle de blocage précède l'autorisation ciblée.

## Compétences mobilisées

Construire une matrice de flux, appliquer le principe de moindre privilège et interpréter l'ordre d'évaluation des règles.
