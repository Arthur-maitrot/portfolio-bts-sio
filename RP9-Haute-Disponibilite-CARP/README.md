[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp9.html)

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




## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Pare-feu principal en fonctionnement normal

J’ai contrôlé les états CARP du premier pfSense.

![Pare-feu principal en fonctionnement normal](../docs/assets/preuves/rp9/carp-master.webp)

*Les deux passerelles virtuelles apparaissent en MASTER.*

### Pare-feu secondaire en veille

J’ai effectué le même contrôle sur le second pfSense.

![Pare-feu secondaire en veille](../docs/assets/preuves/rp9/carp-backup.webp)

*Les deux passerelles sont en BACKUP : les rôles sont correctement différenciés.*

### Mesure de continuité lors de la bascule

Pendant la simulation de panne du pare-feu principal, j’ai laissé un ping s’exécuter.

![Mesure de continuité lors de la bascule](../docs/assets/preuves/rp9/bascule-ping.webp)

*Le bilan montre 62 réponses sur 63 paquets envoyés, soit un seul paquet perdu. Cela mesure la continuité observée pour ce scénario.*

## Analyse

CARP fournit une adresse virtuelle partagée et permet de transférer son rôle entre les deux équipements. pfsync réplique les états des connexions et XMLRPC simplifie la cohérence des règles. Le test démontre une reprise avec une perte brève ; il ne constitue pas un engagement de disponibilité en production.

## Compétences mobilisées

Concevoir un réseau redondant, configurer la synchronisation, mesurer une interruption et documenter un test de reprise.
