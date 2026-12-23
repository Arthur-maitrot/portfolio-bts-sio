[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp7.html)

# RP7 — Publication HTTPS par NAT

Préparer l’accès au serveur web depuis l’extérieur du réseau de la maquette.

**Environnement :** pfSense, NAT, HTTPS

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Rediriger uniquement HTTPS

J’ai configuré une redirection de port sur l’interface WAN du pare-feu. Le trafic TCP 443 doit être dirigé vers Apache sans exposer SSH ou MariaDB.

![Redirection NAT TCP 443 dans pfSense](../docs/assets/preuves/rp7/nat-https.webp)

*La règle associe le port HTTPS du WAN au port HTTPS du serveur interne. L’adresse de destination est masquée.*

## Suivre les connexions

J’ai associé une règle WAN et activé la journalisation pour pouvoir vérifier les flux traités par le pare-feu.

## Limite du test

La configuration NAT et WAN est documentée. Dans les captures conservées, je n’ai pas de validation concluante de l’accès HTTPS depuis un autre poste WAN ni du refus de SSH et MariaDB depuis ce poste. Je ne présente donc pas la publication comme entièrement vérifiée.
