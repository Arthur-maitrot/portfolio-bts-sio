[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp5.html)

# RP5 — Segmentation et filtrage réseau

**Environnement :** pfSense · LAN · SERVEURS · SSH

## Objectif

Isoler les serveurs et contrôler les communications entre les zones.

## Réalisation

Création du segment SERVEURS distinct du LAN. Déplacement du serveur Debian et configuration d'une matrice de flux. Autorisations ICMP et SSH ciblées, blocage du trafic SERVEURS vers LAN et journalisation. Test de l'ordre des règles.

## Tests et résultats

La session SSH depuis le LAN réussit après segmentation. Le ping depuis SERVEURS vers LAN échoue. SSH expire lorsque la règle de blocage précède l'autorisation ciblée.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Test de segmentation depuis le serveur

Depuis Debian, j’ai essayé de joindre un poste du LAN avec ICMP après mise en place du filtrage.

![Test de segmentation depuis le serveur](../docs/assets/preuves/rp5/isolation.webp)

*Aucun des quatre paquets n’a reçu de réponse. Ce test documente le blocage de ce flux précis, sans prétendre prouver à lui seul l’isolation de tous les protocoles.*

## Compétences mobilisées

Construire une matrice de flux, appliquer le principe de moindre privilège et interpréter l'ordre d'évaluation des règles.
