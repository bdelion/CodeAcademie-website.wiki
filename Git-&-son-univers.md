* Zenika : [Les pull-request : comment ça marche, comment en faire une, comment en intégrer une ? ](https://blog.zenika.com/2017/01/24/pull-request-demystifie/)
* Grafikart : [Comprendre Git : Fork & Pull request](https://www.grafikart.fr/formations/git/fork-pull-request)
* fbouquet : [Tutoriel d'utilisation de Git et Github](https://github.com/fbouquet/sogifty/wiki/Tutoriel-d%27utilisation-de-Git-et-Github)
* OpenClassrooms : [Gérez votre code avec Git et GitHub](https://openclassrooms.com/courses/gerer-son-code-avec-git-et-github)
## Commandes utiles :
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
         <li><a href="#">Actu</a></li>
         <li><a href="#">Tableau</a></li>
-        <li><a href="/cours/20171019.html" target="_blank">Cours du 19/10/2017</a></li>
+        <li><a href="cours/20171019.html" target="_blank">Cours du 19/10/2017</a></li>
         <li><a href="#">A propos</a></li>
         <li class="selected">Nous contactez</li>
       </ul>
@@ -57,13 +53,48 @@
           <h4>N'h<C3><A9>sitez pas <C3><A0> nous laisser un message ci-dessous!</h4>
         </div>
         <!-- mailto:bertrand.delion@free.fr?subject=[Code Acad<C3><A9>mie] Demande d'information -->
-        <form action="http://requestbin.fullcontact.com/1jeowrw1" enctype="text/plain" onsubmit="location.href='http://requestbin.fullcontact.com/1jeowrw1?inspect';" method="post">
+        <form action="http://requestbin.fullcontact.com/tcy7sytc" enctype="text/plain" onsubmit="location.href='http://requestbin.fullcontact.com/tcy7sytc?inspect';" method="post">
           <fieldset>
-            <legend>Information <C3><A9>tat civil </legend><label for="nom" class="icon-user">Nom</label><input type="text" name="nom" id="nom" required placeholder="Votre Nom" /><label for="prenom" class="icon-user">Pr<C3><A9>nom</label><input type
-              required placeholder="Votre Pr<C3><A9>nom" />
-            <p>Sexe <input type="radio" name="sexe" id="homme" value="homme" /><label for="homme" class="icon-homme">Homme</label><input type="radio" name="sexe" id="femme" value="femme" /><label for="femme" class="icon-femme">Femme</label></p><labe
-              class="icon-birthday">Date de naissance</label><input type="date" name="datenaissance" id="datenaissance" required="required" placeholder="jj/mm/aaaa" />
-            <!-- <label for="paysnaissance" class="icon-pays">Votre pays de naissance</label><select name="pays" id="pays"><optgroup label="Europe"><option value="espagne">Espagne</option><option value="france" selected>France</option><option value=
+            <legend>Informations personnelles</legend>
+            <label for="nom">Nom</label><input type="text" name="nom" id="nom" required placeholder="Votre Nom" />
+            <label for="prenom">Pr<C3><A9>nom</label><input type="text" name="prenom" id="prenom" required placeholder="Votre Pr<C3><A9>nom" />
+            <fieldset>
+              <legend>Sexe</legend>
+              <input type="radio" name="sexe" id="homme" value="homme" /><label for="homme">Homme</label>
+              <input type="radio" name="sexe" id="femme" value="femme" /><label for="femme">Femme</label>
+            </fieldset>
```