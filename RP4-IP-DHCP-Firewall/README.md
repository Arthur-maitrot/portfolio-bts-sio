[← Tous les projets](../README.md)

# RP4 — Adressage IPv4, DHCP et pare-feu

**Environnement :** pfSense · IPv4 · DHCP

## Objectif

Centraliser l'adressage et contrôler la circulation des paquets dans un LAN de formation.

## Réalisation

Création du réseau interne autour de pfSense, configuration IPv4 statique puis DHCP. Vérification des baux clients et des options de passerelle et DNS. Ajout puis retrait d'une règle de blocage ICMP.

## Tests et résultats

Les baux sont visibles dans pfSense. Le ping Internet passe de 100 % de pertes à 0 % après retrait de la règle de blocage. La résolution des noms peut fonctionner même lorsque les réponses ICMP sont filtrées.

## Compétences mobilisées

Configurer l'adressage IPv4 et DHCP, tester les différentes couches de connectivité et expliquer une règle de pare-feu.
