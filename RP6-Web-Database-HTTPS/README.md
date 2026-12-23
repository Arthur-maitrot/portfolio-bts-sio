[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp6.html)

# RP6 — Services web et HTTPS

Déployer un site dynamique avec une base de données locale et préparer son accès HTTPS.

**Environnement :** Apache, PHP, MariaDB, TLS

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Créer un inventaire dynamique

Sur Debian, j’ai installé Apache, PHP et MariaDB. J’ai créé une table d’équipements, puis ajouté trois lignes de test. L’application utilise un compte SQL aux droits limités.

J’ai ensuite développé une page PHP qui lit cette table et l’affiche dans le navigateur.

![Tableau d’inventaire généré par PHP](../docs/assets/preuves/rp6/inventaire-web.webp)

*Les mêmes trois équipements sont visibles dans la page : PHP accède à la base de données.*

## Limiter l’accès à la base

MariaDB n’a pas besoin d’être accessible depuis les postes clients. J’ai vérifié qu’il écoute sur la boucle locale.

## Passer de HTTP à HTTPS

J’ai créé une autorité de certification de laboratoire, configuré Apache et mis en place une redirection de HTTP vers HTTPS. Depuis Windows, j’ai interrogé les en-têtes HTTP avec curl.exe -I.

![Réponse HTTP 301 et en-tête Location HTTPS](../docs/assets/preuves/rp6/redirection-301.webp)

*Le navigateur est redirigé vers HTTPS. Ce test valide la redirection, pas la confiance du certificat ; l’accès HTTPS par nom est repris dans le RP8.*
