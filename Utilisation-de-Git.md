<center>

# Doc-Git

</center>

# Table of Contents
1. [Présentation de GIT](#git)
2. [Lexique](#lexique)
3. [GIT en ligne de commandes](#command-line)
4. [Utilisation de SourceTree](#sourcetree)
5. [Utilisation de GitKraken](#gitkraken)


## GIT

Git est un logiciel de gestion de versions qui gère l'évolution du code au fil du temps.
On le représente visuellement par un arbre.  
> :warning: Cet outil nécessite des connaissances et une maîtrise afin d'éviter tout problème de conflit ou de régression du code source.

## Lexique

1. **Push** : Pousse les données locales vers le serveur git distant.
2. **Pull** : Récupère l'historique du serveur en mettant à jour les branches locales.
3. **Fetch** : Récupère l'historique du serveur sans l'appliquer sur les branches locales.
4. **Add** : Permet de rajouter des fichiers au projet.
5. **Commit** : Après avoir fais un changement, permet de le valider sur les branches locales.
6. **Rebase** : Récupère tous les changement d'une branches afin d'y appliquer ceux d'une autre branche.  
7. **Merge** : Permet de fusionner des branches. :warning: `Attention aux conflits !`

## Command Line

Plusieurs écoles s'affrontent quand à l'utilisation de git dans de bonnes conditions.

### Pull

### Fetch-Rebase

Dans ce cas-ci, nous allons nous baser les commandes `fetch` et `rebase` qui permettent de garder un certain controle sur l'historique et la gestion des conflits.

## SourceTree

### Présentation

SourceTree est un logiciel d'Atlassian.
Il facilite la gestion de versions avec Git en proposant une interface claire et facile d'utilisation.

Il est capable de se brancher à un projet GitHub ou [Bitbucket](https://bitbucket.org) (plateforme d'Atlassian) facilement.

La visualisation des branches et des commits sous forme de schémas en fait un outil puissant.

Vous pouvez le télécharger [ici.](https://sourcetree.com)

### Utilisation

![SourceTree screenshot](https://github.com/aliceb64/LiPro/blob/wiki/wiki/Resources/Git/SourceTree/PullPushFetch.png?raw=true)

Ce sont les 3 boutons principaux de SourceTree !

## GitKraken

### Présentation

### Utilisation

# Sources

* https://git-scm.com/docs/
* http://www.journaldunet.com/web-tech/developpement/1202965-quelle-est-la-difference-entre-git-pull-et-git-fetch/
* https://git-scm.com/book/fr/v2/Les-branches-avec-Git-Rebaser-Rebasing
