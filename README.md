# Portfolio technique — Arthur Maitrot

**BTS SIO SISR · Première année · IPSSI Saint-Quentin-en-Yvelines**

Je recherche un stage en administration systèmes et réseaux, avec du support informatique, du **26 avril au 26 juin 2027**. Ce dépôt présente les 11 réalisations individuelles de mon parcours, leur contexte, leur configuration, leurs tests et les connaissances acquises.

[**Consulter le portfolio en ligne**](https://arthur-maitrot.github.io/portfolio-bts-sio/)

## Parcours des laboratoires

| RP | Projet | Résultat du TP |
|---|---|---|
| 01 | [Postes clients Windows et Ubuntu](RP1-Postes-Clients/README.md) | Connectivité et état du service vérifiés |
| 02 | [Virtualisation de deux serveurs](RP2-Virtualisation/README.md) | Serveurs déployés et utilisés dans les RP suivants |
| 03 | [Administration Bash et PowerShell](RP3-Bash-PowerShell/README.md) | Commandes illustrées |
| 04 | [Adressage IPv4, DHCP et pare-feu](RP4-IP-DHCP-Firewall/README.md) | Ping bloqué puis rétabli |
| 05 | [Segmentation et filtrage réseau](RP5-Segmentation-Filtrage/README.md) | Isolation du LAN vérifiée |
| 06 | [Services web et HTTPS](RP6-Web-Database-HTTPS/README.md) | Inventaire dynamique et redirection HTTP 301 |
| 07 | [Publication HTTPS par NAT](RP7-Publication-NAT/README.md) | Règle configurée ; test WAN à confirmer |
| 08 | [Active Directory, DNS et GPO](RP8-Active-Directory-DNS-GPO/README.md) | Domaine joint et restrictions appliquées |
| 09 | [Haute disponibilité pfSense](RP9-Haute-Disponibilite-CARP/README.md) | 62 réponses sur 63 au ping Internet |
| 10 | [Supervision avec Zabbix](RP10-Supervision-Zabbix/README.md) | Panne détectée en 33 s |
| 11 | [Gestion de parc et assistance](RP11-Gestion-Parc-GLPI/README.md) | 6 machines inventoriées · 3 tickets clos |

## Architecture de formation

```mermaid
flowchart TD
    W["WAN"] --> P1["pf1"]
    W --> P2["pf2"]
    P1 <-->|"SYNC"| P2
    P1 --> V["Passerelles virtuelles CARP"]
    P2 --> V
    V --> L["LAN — postes clients"]
    V --> S["SERVEURS"]
    S --> A["AD DS / DNS"]
    S --> D["Apache / MariaDB"]
    S --> Z["Zabbix"]
    S --> G["GLPI"]
```

Le réseau évolue progressivement du RP1 au RP11. Les rôles des services et les résultats des tests sont documentés dans chaque fiche. Le diagramme synthétise l'architecture finale et les rôles des services.

## Accéder au portfolio

**[Ouvrir le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/)** : présentation des compétences, infrastructure interactive et 11 fiches illustrées par mes captures.

Le dossier `docs/` contient uniquement les fichiers sources utilisés par GitHub Pages. Pour consulter le site rendu, utiliser le lien ci-dessus plutôt que d’ouvrir les fichiers HTML dans GitHub. 

## Méthode et confidentialité

Toutes les captures du portfolio proviennent de mes propres manipulations, réalisées pendant mes travaux pratiques. Elles sont intégrées aux étapes et aux résultats qu’elles illustrent. Certaines informations sensibles sont masquées ou les captures recadrées. Les documents complets et les informations de configuration restent privés. Les limites de validation sont indiquées en contexte. Voir [les précautions de confidentialité](docs/confidentialite.md).

## Formation

BTS Services informatiques aux organisations, option Solutions d'infrastructure, systèmes et réseaux. Baccalauréat STI2D, spécialité SIN.
