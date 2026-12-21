[← Tous les projets](../README.md)

[Voir cette réalisation sur le portfolio en ligne](https://arthur-maitrot.github.io/portfolio-bts-sio/rp3.html)

# RP3 — Administration Bash et PowerShell

**Environnement :** Bash · PowerShell · Linux · Windows

## Objectif

Administrer les systèmes Windows et Linux par la ligne de commande.

## Réalisation

Comparaison des commandes Bash et PowerShell : ip a et ipconfig, pwd et Get-Location, cp et Copy-Item, mv et Move-Item. Lecture des tables de routage et manipulation de fichiers. Préparation de scripts Hello World.

## Tests et résultats

Les fichiers copiés, renommés et déplacés sont vérifiés par des listes de répertoires. La passerelle NAT répond. L'exécution des scripts annexés reste à confirmer.

## Preuves de réalisation

Captures originales extraites de mon compte rendu de TP, recadrées et masquées si nécessaire pour protéger les informations sensibles.

### Écriture et lecture d’un fichier sous Bash

J’ai écrit un message dans test.txt avec echo, puis lu le fichier avec cat.

![Écriture et lecture d’un fichier sous Bash](../docs/assets/preuves/rp3/bash.webp)

*Le terminal restitue « Bonjour Debian », ce qui confirme que l’écriture et la lecture ont réussi.*

### Création d’un répertoire avec PowerShell

J’ai réalisé l’équivalent côté Windows en créant un répertoire avec New-Item.

![Création d’un répertoire avec PowerShell](../docs/assets/preuves/rp3/powershell.webp)

*La sortie indique le répertoire test dans C:\Users : l’opération a abouti.*

## Compétences mobilisées

Effectuer les opérations courantes d'administration, comprendre les chemins relatifs et vérifier le résultat de chaque commande.
