[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp10.html)

# RP10 — Supervision avec Zabbix

## Objectif

Centraliser la surveillance des serveurs Windows/Linux et des pare-feu, puis vérifier la détection et la résolution automatique d'une panne du site interne.

## Réalisation

1. Clonage d'une VM Debian pour créer le serveur de supervision, avec identité système et clés SSH propres.
2. Installation de Zabbix, de son interface web et de MariaDB ; contrôle de l'état des services.
3. Déploiement d'agents sur le serveur Debian Web et Windows Server. Collecte vérifiée dans Zabbix.
4. Surveillance de pfSense par SNMP avec filtrage du flux UDP 161 depuis le serveur de supervision.
5. Scénario web exécuté toutes les 30 secondes et déclencheur d'indisponibilité de gravité élevée.

| Mode de surveillance | Flux de la maquette |
|---|---|
| Agent Zabbix passif | TCP 10050 |
| SNMP pfSense | UDP 161 depuis la supervision |
| Scénario web | HTTP vers le serveur web |

## Chronologie du test de panne

| Heure relevée | Événement |
|---|---|
| 10:28:58 | Commande date, arrêt d'Apache, état inactive |
| 10:29:31 | Alerte High : site Debian injoignable |
| 10:30:29 | Redémarrage d'Apache, état active |
| 10:31:01 | Alerte automatiquement résolue |

- **33 secondes** entre l'arrêt et l'alerte.
- **32 secondes** entre le redémarrage et la résolution.
- **1 minute 30 secondes** de durée de l'alerte.





## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Arrêt et redémarrage horodatés

Dans le terminal Debian, j’ai relevé l’heure avec date juste avant chaque manipulation et contrôlé Apache avec systemctl is-active.

![Arrêt et redémarrage horodatés](../docs/assets/preuves/rp10/apache-chronologie.webp)

*À 10:28:58, Apache est arrêté (inactive). À 10:30:29, il est relancé (active). Ces deux heures constituent les références du chronométrage.*

### Détection automatique de l’incident

Pendant l’arrêt du service, j’ai consulté la liste des problèmes Zabbix.

![Détection automatique de l’incident](../docs/assets/preuves/rp10/alerte.webp)

*À 10:29:31, « Site web Debian injoignable » apparaît en High / PROBLEM, soit 33 secondes après l’arrêt.*

### Retour automatique à la normale

Après le redémarrage, j’ai vérifié que Zabbix clôturait l’alerte sans intervention manuelle.

![Retour automatique à la normale](../docs/assets/preuves/rp10/resolution.webp)

*La ligne passe à RESOLVED à 10:31:01 ; la durée affichée est 1m 30s. La résolution est constatée 32 secondes après la relance.*

## Analyse

La chronologie distingue l'instant d'arrêt du service et l'instant de détection par la supervision. Le document montre également la perte de communication SNMP lors de l'arrêt de pare-feu principal et le relais CARP de pare-feu secondaire. Les mesures correspondent à ce scénario de laboratoire.

## Compétences mobilisées

Administrer un service Linux, configurer des agents, définir un scénario de surveillance, diagnostiquer et chronométrer une interruption, vérifier la résolution.
