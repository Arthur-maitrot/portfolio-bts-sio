[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp5.html)

# RP5 — Segmentation et filtrage réseau

Séparer les postes des serveurs et limiter les communications entre les zones.

**Environnement :** pfSense, LAN, SERVEURS, SSH

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Séparer le LAN et les serveurs

J’ai créé un réseau SERVEURS distinct du LAN, déplacé le serveur Debian et défini quels flux devaient être autorisés entre les deux zones. Dans ce laboratoire, l’accès SSH depuis le LAN doit être possible, mais les serveurs ne doivent pas initier leurs connexions vers les postes du LAN.

## Contrôler le filtrage

Depuis Debian, j’ai tenté de joindre un poste du LAN.

![Test ICMP depuis le réseau serveur vers le LAN](../docs/assets/preuves/rp5/isolation.webp)

*Les quatre requêtes restent sans réponse : ce flux ICMP est bien bloqué.*

J’ai également testé SSH depuis le LAN. La connexion réussit avec l’autorisation ciblée, mais expire lorsque la règle de blocage est placée avant elle.

## Ce que j’en retiens

L’ordre des règles compte autant que leur contenu. J’ai appris à construire une matrice de flux et à tester séparément chaque protocole, sans déduire d’un seul ping que tous les accès sont bloqués.
