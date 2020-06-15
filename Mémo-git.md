## Workflow
Pour travailler en équipe sur git, on adopte généralement le workflow ci-dessous afin de
* conserver un historique des commits lisibles pour facilement revenir en arrière en cas d'erreur
* séparer le travail de chacun, pour être libre de
  * push un travail incomplet (pour demander de l'aide à quelqu'un, reprendre ce travail sur un autre ordinateur...) sans gêner le reste de l'équipe
  * pull le travail des autres uniquement lorsqu'on en a besoin


1. Créer un Projet
1. Créer un/des milestone/s
1. Créer une/des issue/s
1. Créer une branche
1. Travailler sur sa branche, commit, push
1. Créer une pull request (tag WIP si inachevé)
1. Pair-review puis merge
1. Itérer sur ce processus en revenant à l'étape 2, 3 ou 4

## Howto

_Raccourcis:_

* [Créer un milestone](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#cr%C3%A9er-un-milestone)

* [Créer une issue](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#cr%C3%A9er-une-issue)

* [Créer une branche (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#cr%C3%A9er-une-branche-dans-github-desktop)

* [Changer de branche (Github Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#changer-de-branche-dans-github-desktop)

* [Commit (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#commit-vos-modifications-dans-github-desktop)

* [Fetch (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#fetch-dans-github-desktop)

* [Pull (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#pull-dans-github-desktop)

* [Pull une autre branche (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#pull-une-autre-branche-dans-la-votre-dans-github-desktop)

* [Push (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#push-dans-github-desktop)

* [Créer une Pull Request](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#cr%C3%A9er-une-pull-request)

* [Accepter une Pull Request](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#accepter-une-pull-request)

* [Résoudre un conflit (fichier texte)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git/_edit#r%C3%A9soudre-un-conflit-fichiers-texte)

* [Résoudre un conflit (autres types de fichiers)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git/_edit#r%C3%A9soudre-un-conflit-autres-types-de-fichier)

* [Restaurer un stash (GitHub Desktop)](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git/_edit#restaurer-un-stash-dans-github-desktop)
 

### Créer un milestone
[Page des Milestones](https://github.com/BRousserie/GodsOfGaea/milestones) -> Bouton vert "New milestone"

Choisir un titre pour définir le nouvel objectif, la date pour laquelle il doit être atteinte et décrire ce qui doit être réalisé pour atteindre cet objectif.

### Créer une issue
[Page des Issues](https://github.com/BRousserie/GodsOfGaea/issues) -> Bouton vert "New Issue"

Choisir un titre, puis à droite, assigner les personnes concernées, ajouter le(s) label(s) correspondants, choisir dans quel Projet ajouter l'issue et à quel Milestone il contribue. En commentaire, vous pouvez donner des précision sur le travail à réaliser. Puis cliquer sur "Submit new Issue"

### Créer une branche **_dans GitHub Desktop_**
Raccourci `Ctrl+Shift+N`, ou, en haut de la fenêtre, Branch -> New Branch.

Si vous voulez créer cette branche **à partir d'une autre branche** (pour avoir les mêmes fichiers que cette dernière dans votre nouvelle branche), vous devez vous trouver dans cette autre branche. Sinon, par défaut, la nouvelle branche contiendra les mêmes fichiers que master.

Choisissez un nom qui permet de comprendre à quelle Issue correspond cette branche.  Il n'est pas judicieux de créer une branche par personne : une fois que vous aurez fini de travailler sur une feature, on voudra vous faire un retour avant de merge. Tant que votre branche n'est pas merge, vous ne pourrez pas commit dessus ce qui concerne la prochaine feature sur laquelle vous travaillez, sinon ce travail inachevé devra être merge avec la feature que vous venez de terminer.

### Changer de branche **_dans GitHub Desktop_**
Cliquer sur "Current branch" puis sur la branche désirée :
![Screenshot Branch](https://cdn.discordapp.com/attachments/698574587998371910/698587880381218916/unknown.png)
Si vous avez des modifications locales quand vous changez de branche, un message apparaît, vous demandant si vous voulez laisser vos changements sur votre branche actuelle ou bien les amener sur la branche où vous allez.
Si vous voulez déplacer vos changements sur une autre branche (si vous ne travailliez pas sur votre branche), cochez "Bring my changes". Sinon laissez coché "Leave my changes", et vous pourrez les récupérer en revenant sur votre branche en [restaurant le stash](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git/_edit#restaurer-un-stash-dans-github-desktop)


### Commit vos modifications **_dans GitHub Desktop_**
Dans la liste des fichiers modifiés à gauche, assurez vous que rien n'est anormal (notamment, s'assurer de ne pas avoir de modifications sur les Maps si vous ne les avez pas réellement modifiées). Sinon, clic droit -> Discard Changes sur les fichiers que vous voulez remettre dans leur état initial.

Vous pouvez aussi décocher des fichiers si vous voulez garder vos changements mais ne pas les commit.

En bas, ajoutez un titre résumant en quelques mots ce que vous avez fait, puis cliquez sur Commit.

### Fetch **_dans GitHub Desktop_**
Fetch récupère les commits sur votre branche que vous n'avez pas encore pull, puis push vos commits.
Le bouton se trouve en haut de l'écran, à droite de "Current branch" (au lieu de "Fetch", vous verrez Pull ou Push, selon le contexte...)

### Pull **_dans GitHub Desktop_**
Si vous ne voulez pas push, plutôt que de Fetch, vous pouvez Pull via le raccourci `Ctrl+Shift+P`, ou menu Repository -> Pull

### Pull une autre branche dans la votre **_dans GitHub Desktop_**
Raccourci `Ctrl+Shift+M` ou menu Branch -> Merge into current branch

### Push **_dans GitHub Desktop_**
Pensez toujours à pull avant de push ! Utilisez [Fetch](https://github.com/BRousserie/GodsOfGaea/wiki/M%C3%A9mo-git#fetch-dans-github-desktop) pour être sûr que ça soit fait.

### Créer une Pull Request
Après avoir push sur votre branche, une notification devrait apparaître sur git :

![Screenshot Create Pull Request](https://media.discordapp.net/attachments/698574587998371910/698592917220098058/unknown.png)

Cliquez sur Compare & pull request. 
1. Assurez vous que la pull request se dirige vers la bonne branche : normalement, on pull les features et assets sur `dev`, puis `dev`sur master quand une nouvelle version est prête
2. Choisissez un nom (celui de la branche, par exemple). Ajoutez WIP au début si vous n'avez pas fini votre travail
3. Mettez en commentaire "Closes #X" (X étant le numéro de l'issue correspondant à cette Pull Request)
4. Remplissez les infos à droite
5. Create Pull Request
![Screenshot Pull Request Creation](https://media.discordapp.net/attachments/698574587998371910/698596582572163192/unknown.png)

### Accepter une Pull Request
Si elle est marquée "WIP", **si vous êtes sûr que le travail est terminé**, cliquez sur "Edit" en haut à droite pour enlever "WIP" du titre.
Cliquer sur Merge Pull Request.

***

### Résoudre un conflit (Fichiers texte)
![Screenshot conflit](https://media.discordapp.net/attachments/698574587998371910/698791247174959134/unknown.png)
Tu peux ouvrir le fichier comme tu veux : Alt+Tab dans Visual Studio, passe par l'Explorateur Windows, avec les boutons que git propose, peu importe.
Entre la ligne `<<<<<<< HEAD` et `=======`, c'est le code que tu as commit.
Entre la ligne `=======` et `>>>>>>> _id du commit distant_`, c'est le code que tu viens de pull.
Il faut que tu lises, pour enlever les doublons si il y en a, enlever les lignes de séparation (<<<< ==== >>>>), **t'assurer que le code compile**, puis tu peux commit "Merge [nom du fichier]" et push : problème résolu 👍 

### Résoudre un conflit (Autres types de fichier)
Si le conflit arrive sur un fichier autre que du texte (image, mesh 3D, son, uasset, umap...) git ne **peut pas** fusionner les changements. Demandez sur Discord qui a touché au fichier, ou allez directement regarder l'historique du fichier sur git pour voir qui l'a commit en dernier. Demandez lui donc ce qu'il a fait comme changements, pour savoir si ils sont volontaires, longs à refaire...
Vous pouvez éventuellement cliquer sur Abort Merge sur GitHub Desktop pour annuler le pull, faire une copie de votre fichier en dehors du dossier du projet, pull, choisir de garder la version du fichier qui est sur la branche, puis en ouvrant chaque version du fichier séparément, essayer de copier coller vos changements plutôt que les refaire manuellement.

### Restaurer un stash **_dans GitHub Desktop_**
A gauche, en dessous de la liste des fichiers modifiés et au dessus du champ texte pour commit, un bouton "Stashed Changes" avec une icône jaune devrait apparaître. Sinon, vérifiez que vous êtes sur la branche sur laquelle vous avez stash.
Cliquez sur "Stashed Changes", puis le bouton bleu "Restore" qui vient d'apparaître. Les changements apparaissent de nouveau dans la liste à gauche.

