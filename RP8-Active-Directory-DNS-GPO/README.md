[← Tous les projets](../README.md) · [Voir la fiche sur le site](https://arthur-maitrot.github.io/portfolio-bts-sio/rp8.html)

# RP8 — Active Directory, DNS et GPO

Centraliser les utilisateurs, les postes et les stratégies dans un domaine Windows.

**Environnement :** Windows Server, AD DS, DNS, GPO, Windows 11

Toutes les captures ci-dessous proviennent de mes propres manipulations en TP. Certaines informations sensibles sont masquées.

## Mettre en place le domaine

J’ai promu Windows Server en contrôleur de domaine AD DS, configuré DNS puis distribué le DNS du domaine par DHCP. J’ai ensuite joint mon poste Windows 11 Pro au domaine.

## Organiser les comptes

J’ai créé plusieurs unités d’organisation pour séparer les services Informatique, Commercial et Direction. Les utilisateurs et groupes de test me permettent d’appliquer des règles différentes selon leur service.

## Gérer les stratégies de groupe

J’ai configuré une GPO de fond d’écran pour Informatique et une restriction d’accès au Panneau de configuration pour Commercial. Après l’application des stratégies, j’ai vérifié leur présence avec gpresult et testé l’accès depuis le poste client.

![Refus d’accès au Panneau de configuration après application de la GPO](../docs/assets/preuves/rp8/restriction-gpo.webp)

*La fenêtre « Restrictions » apparaît : l’utilisateur de test n’a plus accès au Panneau de configuration.*

## DNS et site interne

J’ai également configuré un enregistrement DNS pour le site web du RP6. Le nom du site se résout, le port TCP 443 répond et j’ai accédé à la page en HTTPS par son nom.
