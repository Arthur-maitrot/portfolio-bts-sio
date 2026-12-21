[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp6.html)

# RP6 — Services web et HTTPS

**Environnement :** Apache · PHP · MariaDB · TLS

## Objectif

Mettre en place un service web dynamique et une connexion chiffrée.

## Réalisation

Installation d'Apache, PHP et MariaDB sur Debian. Création d'une table d'inventaire, d'un compte applicatif limité à la lecture et d'une page dynamique. Limitation de l'écoute de MariaDB à la boucle locale. Création d'une CA de laboratoire et redirection HTTP vers HTTPS.

## Tests et résultats

Trois lignes d'inventaire s'affichent en local ; l'écoute MariaDB est limitée à la machine. Le client obtient une redirection HTTP 301 vers HTTPS. Le chargement HTTPS par nom est illustré au RP8.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Consultation de l’inventaire dynamique

Après la mise en place d’Apache, PHP et MariaDB, j’ai affiché la page d’inventaire créée pour le TP.

![Consultation de l’inventaire dynamique](../docs/assets/preuves/rp6/inventaire-web.webp)

*Le tableau contient trois enregistrements de matériel : la page générée est bien accessible.*

### Vérification de la redirection HTTPS

Depuis Windows, j’ai interrogé les en-têtes HTTP avec curl.exe -I.

![Vérification de la redirection HTTPS](../docs/assets/preuves/rp6/redirection-301.webp)

*Le code 301 Moved Permanently et l’en-tête Location en HTTPS confirment la redirection. L’adresse est masquée ; ce test ne suffit pas à valider la confiance du certificat.*

## Compétences mobilisées

Déployer des services web, limiter les privilèges SQL et comprendre les certificats et les redirections.
