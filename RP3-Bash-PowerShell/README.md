[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp3.html)

# RP3 — Administration Bash et PowerShell

Manipuler les fichiers, lire les paramètres réseau et administrer les systèmes en ligne de commande.

**Environnement :** Bash, PowerShell, Linux, Windows

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Travailler avec les fichiers

J’ai comparé les commandes Bash et PowerShell pour créer des dossiers, copier, déplacer ou supprimer des fichiers. Pour chaque opération, je contrôle le résultat dans le terminal.

![Écriture et lecture de test.txt sous Bash](../docs/assets/preuves/rp3/bash.webp)

*Après avoir écrit le texte avec echo, cat restitue « Bonjour Debian ».*

![Création d’un dossier avec PowerShell](../docs/assets/preuves/rp3/powershell.webp)

*New-Item crée un répertoire test dans C:\Users.*

## Diagnostic système et réseau

J’ai utilisé ip a, ipconfig, ip route et Get-NetRoute pour lire les paramètres réseau, puis testé la connexion à la passerelle NAT. J’ai également appris à consulter les processus en cours.

## Mes premiers scripts

J’ai préparé de petits scripts Hello World en Bash et en PowerShell. Les comptes rendus illustrent la préparation des scripts, mais je n’y ai pas conservé de sortie d’exécution concluante.
