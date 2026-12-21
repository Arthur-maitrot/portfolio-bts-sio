[← Tous les projets](../README.md)

# RP8 — Active Directory, DNS et GPO

**Environnement :** AD DS · DNS · GPO · Windows 11

## Objectif

Mettre en place une administration centralisée des postes et des utilisateurs.

## Réalisation

Promotion de Windows Server en contrôleur de domaine AD DS, configuration DNS et distribution du DNS du domaine par DHCP. Jonction de Windows 11 au domaine ; création des unités d'organisation, comptes de test et stratégies de groupe. Configuration de la résolution du site interne et de son certificat.

## Tests et résultats

Le poste rejoint le domaine ; le nom du site se résout et TCP 443 répond. La stratégie Informatique est associée à un fond d'écran ; la restriction du Panneau de configuration Commercial est démontrée et gpresult affiche la GPO appliquée.

## Compétences mobilisées

Administrer un domaine, organiser les comptes, gérer le DNS et vérifier l'application d'une GPO côté utilisateur.
