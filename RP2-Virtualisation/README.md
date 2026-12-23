[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp2.html)

# RP2 — Virtualisation de deux serveurs

Préparer les serveurs qui serviront aux prochains travaux pratiques.

**Environnement :** VirtualBox, Windows Server 2025, Debian 13

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Ressources et installation

J’ai créé deux VM serveur en adaptant les ressources à leur rôle et à celles de mon ordinateur. J’ai préparé les disques virtuels, monté les ISO et installé Debian et Windows Server.

## Réseau et état de référence

J’ai configuré les interfaces en NAT individuel et vérifié la connectivité de Windows Server. Une fois la machine prête, j’ai créé un instantané afin de pouvoir revenir à un état connu.

![Instantané Windows Server dans VirtualBox](../docs/assets/preuves/rp2/instantane.webp)

*Le snapshot « Windows server Ready » est mon point de départ pour les prochains RP.*

## Ce que j’en retiens

Le dimensionnement et les instantanés sont utiles pour travailler sur une infrastructure sans devoir réinstaller un serveur à chaque erreur. Ces deux serveurs sont réutilisés dans la suite du parcours.
