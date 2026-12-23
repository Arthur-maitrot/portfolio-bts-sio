[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp10.html)

# RP10 — Supervision avec Zabbix

Surveiller des équipements et mesurer la détection et la résolution d’une panne web.

**Environnement :** Zabbix, SNMP, Apache, Debian, Windows Server

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Installer et superviser les hôtes

J’ai cloné une VM Debian pour créer un serveur de supervision dédié, puis installé Zabbix et MariaDB. J’ai déployé des agents sur Debian Web et Windows Server et ajouté pfSense en SNMP, en limitant le flux UDP 161 à la supervision.

| Surveillance | Flux utilisé |
| --- | --- |
| Agent Zabbix passif | TCP 10050 |
| SNMP pfSense | UDP 161 |
| Scénario web | HTTP vers le serveur web |

## Configurer le contrôle du site

J’ai ajouté un scénario web pour vérifier la disponibilité d’Apache toutes les 30 secondes et créé un déclencheur d’indisponibilité de gravité élevée.

## Provoquer une panne et observer Zabbix

Le 10 décembre 2026, j’ai relevé l’heure avec date juste avant d’arrêter Apache, puis vérifié l’état du service. J’ai fait la même chose au redémarrage pour pouvoir chronométrer le test.

![Commandes date, arrêt, contrôle et redémarrage d’Apache](../docs/assets/preuves/rp10/apache-chronologie.webp)

*Arrêt à 10:28:58 (inactive), redémarrage à 10:30:29 (active).*

Pendant la panne, j’ai consulté les problèmes dans Zabbix.

![Alerte High du site Debian injoignable](../docs/assets/preuves/rp10/alerte.webp)

*L’alerte apparaît à 10:29:31, 33 secondes après l’arrêt.*

Après avoir redémarré Apache, j’ai attendu que la supervision constate le retour du service.

![Alerte Zabbix résolue automatiquement](../docs/assets/preuves/rp10/resolution.webp)

*À 10:31:01, l’alerte passe à RESOLVED sans clôture manuelle.*

| Étape | Heure |
| --- | --- |
| Arrêt Apache | 10:28:58 |
| Alerte High | 10:29:31 |
| Relance Apache | 10:30:29 |
| Résolution | 10:31:01 |

## Bilan

Dans ce test, Zabbix a détecté la panne en 33 secondes puis la reprise en 32 secondes. L’alerte est restée ouverte 1 minute et 30 secondes. J’ai aussi observé la perte de communication SNMP lors de l’arrêt du pare-feu principal et le relais CARP du secondaire.
