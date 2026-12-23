[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp1.html)

# RP1 — Postes clients Windows et Ubuntu

Installer deux postes de travail, vérifier leur réseau et préparer leur administration à distance.

**Environnement :** VirtualBox, Windows 11, Ubuntu, SSH

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Installation des postes

J’ai commencé par préparer deux machines virtuelles dans VirtualBox, l’une sous Windows 11 et l’autre sous Ubuntu. J’ai installé les systèmes et configuré les cartes réseau en mode pont pour pouvoir effectuer les premiers tests de communication.

## Vérifier la connexion

Pour différencier une panne réseau d’un problème DNS, j’ai testé une adresse IP puis un nom de domaine. Le ping vers google.fr sous Windows reçoit quatre réponses : la résolution du nom et la communication ICMP fonctionnent.

## Accès à distance sous Linux

J’ai installé OpenSSH sur Ubuntu et vérifié son état avec systemctl. Le service est démarré et activé au démarrage.

![Statut du service OpenSSH](../docs/assets/preuves/rp1/ssh-actif.webp)

*Le service est active (running) et enabled. Cela confirme son fonctionnement côté serveur, mais pas à lui seul la réussite d’une authentification distante.*

## Ce que j’en retiens

Ce premier RP m’a appris à tester le réseau avant de chercher un problème applicatif et à distinguer un service installé d’un service réellement accessible.
