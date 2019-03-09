* Zenika : [Les pull-request : comment ça marche, comment en faire une, comment en intégrer une ? ](https://blog.zenika.com/2017/01/24/pull-request-demystifie/)
* Grafikart : [Comprendre Git : Fork & Pull request](https://www.grafikart.fr/formations/git/fork-pull-request)
* fbouquet : [Tutoriel d'utilisation de Git et Github](https://github.com/fbouquet/sogifty/wiki/Tutoriel-d%27utilisation-de-Git-et-Github)
* OpenClassrooms :
   * [Gérez votre code avec Git et GitHub](https://openclassrooms.com/courses/gerer-son-code-avec-git-et-github)
   * [Gérez vos codes source avec Git](https://openclassrooms.com/courses/gerez-vos-codes-source-avec-git)
## En ligne de commande :
* [Lignes de commande principales](https://gist.github.com/aquelito/8596717)
## Tester Git en ligne :
* CodeSchool : [tryGit](https://try.github.io)
## GitFlow
### Aide mémoire en français :
* https://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html#getting_started
### Autre resource plus poussée :
* https://github.com/nvie/gitflow/wiki/Command-Line-Arguments
## Égailler les commits
* https://gitmoji.carloscuesta.me/
## Ouverture d'un repositorie :
* A partir d'un dossier existant :
```bash
cd existing_folder
echo "# Test" >> README.md
git init
git remote add origin https://github.com/bdelion/Test.git
git add .
git commit -m "Initial commit"
git push -u origin master
```
## Commandes utiles :
* Afficher la configuration globale de Git :
```
git config -l
```
ce qui donne par exemple
```
user.name=bertrand.delion
user.email=bertrand.delion@free.fr
alias.lg=log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all
alias.lc=oneline ORIG_HEAD.. --stat --no-merges
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
remote.origin.url=https://github.com/bdelion/website
remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
branch.master.remote=origin
branch.master.merge=refs/heads/master
```
* Paramétrer son nom et son adresse e-mail :
```
git config --global user.name "Bertrand DELION"
git config --global user.email bertrand.delion@free.fr
```
* Afficher la branche local sur laquelle on travaille :
```
git status -sb
```
ce qui donne par exemple
```
## contact-evol-local
```
* Afficher les branches locales :
```
git branch -vv
```
ce qui donne par exemple
```
* contact-evol-local 3fa58f6 Import des polices de caracteres dans les fichiers CSS & Mise en forme de l'entete du formulaire de Contact
  master             b55c0c5 [origin/master] Correction path fond formulaire de contact & reprise readme.md

```
* Afficher les branches locales et distantes cassociées :
```
git branch -av
```
ce qui donne par exemple
```
* contact-evol-local    3fa58f6 Import des polices de caracteres dans les fichiers CSS & Mise en forme de l'entete du formulaire de Contact
  master                b55c0c5 Correction path fond formulaire de contact & reprise readme.md
  remotes/origin/HEAD   -> origin/master
  remotes/origin/master b55c0c5 Correction path fond formulaire de contact & reprise readme.md
```
* Afficher les URLs des dépôts distants :
```
git remote -v
```
ce qui donne par exemple
```
origin  https://github.com/bdelion/website (fetch)
origin  https://github.com/bdelion/website (push)
```
* Afficher le nombre commit par utilisateur :
```
git shortlog -sn
```
ce qui donne par exemple
```
    38  bertrand.delion
     2  Bertrand DELION
     1  St<C3><A9>phane DAVIET
```
* Afficher un résumé des commits entre 2 dates :
```
git shortlog --since="01 Jan 2018" --before="01 Feb 2018"
```
ce qui donne par exemple
```
bertrand.delion (7):
      Corrections pour mise en flex
      dans les fichiers de 'sauvegarde'
      Menage dans les fichiers images
      Correction logo path
      Menage dans les fichiers de style 'sauvegarde'
      Cours du 15/01/2018
      Cours du 22/01/2018
```
* Comparer le dépôt local avec le distant :
```
git diff origin/master
```
ce qui donne par exemple
```HTML
diff --git a/contact.html b/contact.html
index ac0e67e..9ecdb3c 100644
--- a/contact.html
+++ b/contact.html
@@ -7,10 +7,6 @@
   <title>.:Code Academie :: Contact:.</title>
   <!-- Description de l'encodage utilis<C3><A9> (pour les caract<C3><A8>res accentu<C3><A9>s) -->
   <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
-  <!-- Import des Polices de caract<C3><A8>res -->
-  <style>
-    @import url('https://fonts.googleapis.com/css?family=Kaushan+Script|Poppins:400,700');
-  </style>
   <!-- Reset StyleSheet -->
   <link rel="stylesheet" title="reset" type="text/css" href="css/html5reset-1.6.1.css" />
   <!-- D<C3><A9>claration des ressources externes: CSS -->
@@ -38,10 +34,10 @@
     <nav>
       <h2>Menu</h2>
       <ul>
-        <li><a href="/">Accueil</a></li>
+        <li><a href="index.html">Accueil</a></li>
```
* Poussez une branche sur le dépôt distant :
```
git push origin [name_of_your_new_branch]
```
* Mettre à jour son local après des Pull/Merge Request avec suppression de branches
```
git fetch --all --prune
```