[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp11.html)

# RP11 — Gestion de parc et assistance avec GLPI

Inventorier le parc de la maquette et traiter les demandes de support de la création à la clôture.

**Environnement :** GLPI, GLPI Agent, Windows, Linux

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Déployer les agents et inventorier le parc

J’ai commencé par un inventaire manuel des postes et serveurs, puis installé GLPI sur une VM Debian dédiée. J’ai configuré GLPI Agent sur six machines Windows et Linux et vérifié la remontée des inventaires. Sur pfSense, j’ai limité l’accès au service HTTP nécessaire depuis le LAN.

![Inventaire de six machines dans GLPI](../docs/assets/preuves/rp11/inventaire.webp)

*Les six systèmes sont recensés : Windows Server, Windows 11, Ubuntu et trois serveurs Debian. Les identifiants sont masqués.*

| Machine | Rôle |
| --- | --- |
| Windows 11 Pro | Poste client |
| Ubuntu | Poste client |
| Windows Server | Contrôleur de domaine |
| Debian Web | Application web |
| Debian Supervision | Zabbix |
| Debian GLPI | Gestion de parc |

## Comparer les données

J’ai comparé l’inventaire GLPI avec mon tableau manuel : système, processeur, mémoire et disque. J’ai aussi exporté la liste au format CSV.

Les données remontées sont utiles pour gagner du temps, mais je vérifie les écarts directement sur les machines, par exemple la mémoire utilisable sous Linux.

## Traiter les tickets

J’ai créé des comptes de test Self-Service et Technician et associé le poste Windows 11 au demandeur. Depuis le compte technicien, j’ai pris en charge trois incidents simulés : attribution, passage en cours, solution, résolution puis clôture.

| Demande | Priorité | État final |
| --- | --- | --- |
| Imprimante indisponible | Moyenne | Clos |
| Mot de passe oublié | Haute | Clos |
| Site interne lent | Moyenne | Clos |

![Liste des trois tickets clôturés dans GLPI](../docs/assets/preuves/rp11/tickets-clos.webp)

*Les trois demandes simulées portent le statut Clos. Les priorités et les dates retracent leur traitement.*

## Ce que j’en retiens

Ce RP m’a appris à relier le support à l’inventaire du matériel, à différencier les droits d’un utilisateur et d’un technicien et à garder une trace des interventions. J’ai également utilisé un dossier partagé VirtualBox pour récupérer les exports malgré l’absence d’accès Internet dans la VM.
