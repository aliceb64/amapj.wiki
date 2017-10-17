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

L'outil git est un outil extrêmement puissant offrant des utilisations variées. Prenons un exemple.

### Première étape : travailler en local et mettre à jour le dépôt distant

Nous commençons par cloner un dépôt distant :

```sh
$ git clone [lien du dépôt]
```

Maintenant nous souhaitons commencer à travailler sur une fonctionnalité. Pour ce faire, nous allons créer une branche afin de ne pas polluer les branches sur lesquelles d'autres personnes peuvent travailler :

```sh
$ git checkout -b [nom de la branche]
```

Dans le cadre de cette fonctionnalité, nous modifions des fichiers et en ajoutons. Afin de sauvegarder ces changements, nous indiquons que nous avons ajouté des fichiers :

```sh
$ git add [* ou /chemin/vers/le/fichier]
```

Puis nous "sauvegardons" ces changements en y ajoutant une brève description :

```sh
$ git commit -m "[Description de la/des modifications.]"
```

> :question: Mais il n'y a aucun changement(s) sur le dépôt distant, c'est normal ?

Tout à fait. Afin de pouvoir visualiser les changements sur le serveur, il faut les lui envoyer. Pour ce faire, il faut utiliser la commande `push`.

> :warning: Avant d'envoyer les données sur le dépôt, il faut vérifier que nous sommes bien à jour avec le dépôt distant. Pour ce faire, il faut récupérer l'historique du dépôt distant avec cette commande :

```sh
$ git fetch -a
```

Cette commande peut aboutir à deux résultats différents :
* soit des changements ont eu lieu sur le dépôt ;
* soit aucun changements n'a eu lieu.

Dans le premier cas, si des changements ont eu lieu sur votre branche, remettez vous à jour à l'aide de la commande suivante (:warning: Attention aux conflits !) :

```sh
$ git rebase origin/[nom de votre branche]
```

Dans les autres cas, vous pouvez envoyer vos changements.

```sh
$ git push
```

> :warning: Cette commande envoie seulement les changements que vous avez effectué sur la branche courante. (Vérifiez bien sur quelle branche vous vous trouvez avant de la lancer !)

### Seconde étape : Préparer une merge request

Après un travail acharné, nous considérons que notre features est parfaite. Ainsi, nous voulons la réintégrer avec le projet principal.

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

---
# Sources

* [Git-scm.com](https://git-scm.com/docs/).
* [Quelle est la différence entre git pull et git fetch](http://www.journaldunet.com/web-tech/developpement/1202965-quelle-est-la-difference-entre-git-pull-et-git-fetch/).
* [Les branches avec git rebaser rebasing](https://git-scm.com/book/fr/v2/Les-branches-avec-Git-Rebaser-Rebasing).
* [Bien utiliser git merge et git rebase](https://delicious-insights.com/fr/articles/bien-utiliser-git-merge-et-rebase/).
