[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp11.html)

# RP11 — Gestion de parc et assistance avec GLPI

## Objectif

Centraliser les équipements Windows et Linux et organiser le traitement des demandes de support, en distinguant le rôle du demandeur et celui du technicien.

## Réalisation

1. Inventaire manuel des postes et serveurs, puis installation de GLPI sur une VM Debian dédiée.
2. Activation de l'inventaire natif et déploiement de GLPI Agent sur six machines. Vérification du service et forçage d'un inventaire lorsque nécessaire.
3. Autorisation HTTP ciblée vers GLPI depuis le LAN et règle de blocage des autres flux vers ce serveur.
4. Comparaison des données remontées avec le relevé manuel. Export CSV de l'inventaire.
5. Création de comptes de test Self-Service et Technician, association du poste Windows 11 au demandeur.

## Résultats

| Équipement inventorié | Rôle |
|---|---|
| Windows 11 Pro | Poste client |
| Ubuntu | Poste client |
| Windows Server | Contrôleur de domaine |
| Debian Web | Serveur applicatif |
| le serveur de supervision | Supervision Zabbix |
| Serveur GLPI | Gestion de parc |


## Traitement des demandes simulées

Les trois tickets sont liés au poste Windows 11 et ont été pris en charge depuis le compte technicien.

| Demande | Priorité | État final |
|---|---|---|
| Imprimante indisponible | Moyenne | Clos |
| Mot de passe oublié | Haute | Clos |
| Site interne lent | Moyenne | Clos |

Le cycle testé comprend la création, l'attribution, le passage en cours, la saisie d'une solution, la résolution et la clôture. Les interventions sont des simulations de formation.


## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Inventaire des six machines

Après déploiement des agents GLPI sous Windows et Linux, j’ai contrôlé la liste des ordinateurs.

![Inventaire des six machines](../docs/assets/preuves/rp11/inventaire.webp)

*Les six lignes de la colonne système d’exploitation montrent Windows Server, Windows 11, Ubuntu et trois Debian. Les noms et identifiants de machines ne sont pas publiés.*

### Vérification de la clôture des tickets

Après traitement des trois incidents simulés depuis le compte technicien, j’ai vérifié leur statut dans le tableau de suivi.

![Vérification de la clôture des tickets](../docs/assets/preuves/rp11/tickets-clos.webp)

*Les trois tickets (site lent, mot de passe oublié, imprimante) apparaissent Clos. Les dates et priorités montrent la traçabilité du suivi dans GLPI.*

## Retour d'expérience

Une difficulté de téléchargement de l'agent a été contournée en utilisant un dossier partagé VirtualBox. La collecte automatique complète le relevé manuel : certaines informations, telles que la mémoire affichée comme utilisable par Linux, nécessitent encore une vérification directe.

## Compétences mobilisées

Inventorier un parc, déployer un agent, gérer les profils, tracer une intervention et documenter les incidents.
