[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp4.html)

# RP4 — Adressage IPv4, DHCP et pare-feu

**Environnement :** pfSense · IPv4 · DHCP

## Objectif

Centraliser l'adressage et contrôler la circulation des paquets dans un LAN de formation.

## Réalisation

Création du réseau interne autour de pfSense, configuration IPv4 statique puis DHCP. Vérification des baux clients et des options de passerelle et DNS. Ajout puis retrait d'une règle de blocage ICMP.

## Tests et résultats

Les baux sont visibles dans pfSense. Le ping Internet passe de 100 % de pertes à 0 % après retrait de la règle de blocage. La résolution des noms peut fonctionner même lorsque les réponses ICMP sont filtrées.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Avant la réouverture du flux ICMP

J’ai effectué un ping de quatre paquets après application de la règle de blocage.

![Avant la réouverture du flux ICMP](../docs/assets/preuves/rp4/ping-bloque.webp)

*Le bilan indique 0 réponse sur 4 et 100 % de pertes.*

### Après modification du filtrage

J’ai répété le même test après avoir rétabli l’autorisation.

![Après modification du filtrage](../docs/assets/preuves/rp4/ping-retabli.webp)

*Les quatre paquets ont reçu une réponse (0 % de pertes). Cette comparaison démontre l’effet de la règle sur le test ICMP.*

## Compétences mobilisées

Configurer l'adressage IPv4 et DHCP, tester les différentes couches de connectivité et expliquer une règle de pare-feu.
