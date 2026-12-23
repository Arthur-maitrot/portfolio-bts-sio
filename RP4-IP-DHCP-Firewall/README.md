[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp4.html)

# RP4 — Adressage IPv4, DHCP et pare-feu

Configurer un réseau interne et observer l’effet du filtrage sur la connectivité.

**Environnement :** pfSense, IPv4, DHCP

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Configuration du LAN

J’ai mis en place pfSense comme passerelle du réseau. Après des essais en adressage statique, j’ai activé DHCP pour distribuer automatiquement les adresses, la passerelle et le DNS, puis vérifié les baux dans l’interface.

## Tester une règle de pare-feu

J’ai créé une règle de blocage ICMP sur le LAN. Pour constater son effet, j’ai envoyé quatre requêtes ping depuis Debian.

![Ping bloqué par le filtrage ICMP](../docs/assets/preuves/rp4/ping-bloque.webp)

*Aucune réponse : 100 % de pertes.*

J’ai ensuite retiré cette règle et laissé les autorisations du LAN s’appliquer normalement.

![Ping rétabli après modification du pare-feu](../docs/assets/preuves/rp4/ping-retabli.webp)

*Le même test donne quatre réponses et 0 % de pertes.*

## Ce que j’en retiens

Un ping qui échoue ne signifie pas forcément qu’une machine est hors ligne : les règles peuvent filtrer ICMP indépendamment des autres protocoles.
