[← Tous les projets](../README.md)

# RP9 — Haute disponibilité des pare-feu pfSense

## Objectif

Garantir la continuité des communications de la maquette lors d'une indisponibilité du pare-feu principal. Le test porte sur deux instances virtuelles de pfSense.

## Architecture et réalisation

- Deux pare-feu, pare-feu principal et pare-feu secondaire, reliés au LAN, à la zone SERVEURS et à un réseau dédié SYNC.
- Adresses propres à chaque nœud et passerelles virtuelles CARP pour les deux zones.
- Synchronisation des états par pfsync et des règles par XMLRPC de pare-feu principal vers pare-feu secondaire.
- Contrôle MASTER/BACKUP, puis test de bascule depuis Windows 11.

```mermaid
flowchart TD
    W["WAN"] --> P1["pare-feu principal MASTER"]
    W --> P2["pare-feu secondaire BACKUP"]
    P1 <-->|"pfsync / XMLRPC"| P2
    P1 --> V["Passerelles virtuelles CARP"]
    P2 --> V
    V --> L["LAN"]
    V --> S["SERVEURS"]
```

## Validation

| Vérification | Résultat consigné |
|---|---|
| CARP avant panne | pare-feu principal MASTER, pare-feu secondaire BACKUP |
| Synchronisation des règles | Règles présentes sur pare-feu secondaire après synchronisation |
| Bascule | pare-feu secondaire devient MASTER |
| Ping Internet pendant le test | 63 envoyés, 62 reçus, 1 perdu (environ 1,6 %) |




## Analyse

CARP fournit une adresse virtuelle partagée et permet de transférer son rôle entre les deux équipements. pfsync réplique les états des connexions et XMLRPC simplifie la cohérence des règles. Le test démontre une reprise avec une perte brève ; il ne constitue pas un engagement de disponibilité en production.

## Compétences mobilisées

Concevoir un réseau redondant, configurer la synchronisation, mesurer une interruption et documenter un test de reprise.
