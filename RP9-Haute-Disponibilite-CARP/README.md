[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp9.html)

# RP9 — Haute disponibilité pfSense

Maintenir la connectivité lors d’une panne simulée du pare-feu principal.

**Environnement :** pfSense, CARP, pfsync, XMLRPC

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Deux pare-feu, un réseau redondant

J’ai relié deux pfSense au LAN, à la zone SERVEURS et à un réseau SYNC dédié. CARP fournit des passerelles virtuelles communes. J’ai configuré pfsync pour synchroniser les états de connexion et XMLRPC pour synchroniser les règles.

## Vérifier les rôles CARP

Avant de simuler une panne, j’ai vérifié les états des deux équipements.

![État CARP du premier pfSense](../docs/assets/preuves/rp9/carp-master.webp)

*En fonctionnement normal, le pare-feu principal est MASTER pour les deux passerelles.*

![État CARP du second pfSense](../docs/assets/preuves/rp9/carp-backup.webp)

*Le second équipement est BACKUP pour les mêmes passerelles.*

## Simuler une panne

Depuis Windows 11, j’ai lancé un ping continu vers Internet, puis arrêté le pare-feu principal. Le secondaire est devenu MASTER.

![Bilan du ping pendant la bascule CARP](../docs/assets/preuves/rp9/bascule-ping.webp)

*Sur 63 paquets envoyés, 62 ont été reçus et un seul a été perdu.*

## Ce que j’en retiens

Le test m’a permis de comprendre la différence entre la redondance des passerelles et la synchronisation des connexions. Il montre une interruption brève dans ma maquette, pas une garantie de disponibilité en production.
