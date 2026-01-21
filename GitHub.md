# Table des matières

[Créer un dépôt GitHub à partir d'un fichier local](#creer-un-depot-github-a-partir-d-un-fichier-local)

[Ajouter un fichier à un dépôt](#ajouter-un-fichier-a-un-depot)

[Guide](#guide)

# Créer un dépôt GitHub à partir d'un fichier local

[cf](https://gemini.google.com/app/98fd6d8bb02911b3)


## Étape 1 : Créer le dépôt sur GitHub
* Connectez-vous à votre compte sur [github.com](https://github.com/).
* Cliquez sur le bouton "+" en haut à droite, puis sur "New repository".
* Donnez un nom à votre dépôt (ex: ATOMOD).
* Important : Ne cochez pas "Initialize this repository with a README" (nous allons le faire depuis votre ordinateur).
* Cliquez sur Create repository.
* Copiez l'URL qui s'affiche (elle ressemble à https://github.com/votre-pseudo/ATOMOD.git).

## Étape 2 : Initialiser Git sur votre ordinateur
* Ouvrez votre terminal et déplacez-vous dans votre dossier de travail (cd /home/bulou/ownCloud/zim/Projets/PEPR_DIADEM/Modelisation/ATOMOD)
* Ensuite, exécutez les commandes suivantes pour transformer ce dossier en dépôt Git local et y ajouter votre fichier :
<pre>
1. Initialiser le dépôt local
    git init
</pre>
<pre>
2. Ajouter votre script à la liste des fichiers à envoyer
    git add Stand_Alone_ATOMOD.py
</pre>
<pre>
3. (Optionnel mais recommandé) Ajouter un fichier d'introduction
   echo "# Projet ATOMOD" > README.md
   git add README.md
</pre>
<pre>
4. Créer votre premier point de sauvegarde (commit)
   git commit -m "Premier commit : Ajout du script Stand_Alone_ATOMOD.py"
</pre>
<pre>
5. Renommer la branche principale en 'main'
   git branch -M main
</pre>

## Étape 3 : Relier et envoyer vers GitHub
  Maintenant, vous devez connecter votre dossier local au dépôt vide que vous avez créé sur GitHub (utilisez l'URL copiée à l'étape 1) :
<pre>
1. Lier le dépôt local au dépôt distant (GitHub)
   git remote add origin https://github.com/votre-pseudo/ATOMOD.git
ou
   git remote set-url origin git@github.com:hbulou/ATOMOD.git         # pour utliser ssh avec une clefs publique
</pre>
<pre>
2. Envoyer vos fichiers vers GitHub
   git push -u origin main
</pre>

# Ajouter un fichier à un dépôt

Si vous avez un fichier script.py dans un dossier nommé src, utilisez son chemin relatif :
<pre>
1. Ajouter un fichier spécifique situé dans un sous-dossier
   git add src/script.py
</pre>
<pre>
2. Ajouter tout le contenu d'un répertoire
  Pour ajouter tous les fichiers d'un dossier d'un seul coup :
  git add nom_du_repertoire/
</pre>
<pre>
3. Ajouter tous les fichiers modifiés (la méthode "globale")
Si vous avez ajouté ou modifié plusieurs fichiers un peu partout, vous pouvez tout ajouter d'un coup avec :
  git add .
(Le point . signifie "ici et tous les sous-répertoires")
</pre>

Il ne suffit pas de faire git add pour que le fichier soit sur GitHub. Il faut suivre ces trois étapes :
<pre>
git add : Vous placez le fichier dans la "zone de transit" (Staging Area). C'est comme préparer un carton avant un déménagement.

git commit -m "votre message" : Vous validez les changements. C'est comme fermer le carton et y coller une étiquette.

git push : Vous envoyez le tout sur les serveurs de GitHub.
</pre>

<pre>
 Vérifier ce qui est prêt à être envoyé
À tout moment, vous pouvez taper cette commande pour voir quels fichiers sont suivis (en vert) ou non suivis (en rouge) : 
   git status
</PRE>

----------------------------------------------------------------------------------
# Guide
[référence](#2)

## Commandes à utiliser tous les jours

<pre>
git status            # Où en suis-je ? Qu'est-ce qui a changé ?
git add .             # Ajouter toutes les modifications à l'index 
git commit -m "msg"   # Enregistrer cet instantané
git push              # L'envoyer sur le cloud
git pull              # Récupérer les modifications des autres
</pre>

## Les commandes « Oh mince » (quand on fait une bêtise)

<pre>
git reset --hard     # Solution radicale : tout annuler
git revert <commit>  # Annuler poliment (conserve l'historique)
git stash            # Masquer temporairement les modifications
git stash pop        # Restaurer les modifications
</pre>

## Maîtrise des branches (Utilisation des fonctionnalités) :

<pre>
git branch       # Lister les branches 
git checkout -b  # Créer une nouvelle branche 
git merge        # Fusionner les branches 
git rebase       # Rendre l'historique plus clair (dangereux, mais amusant )
</pre>
----------------------------------------------------------------------------------
# Bibliographie
[1] [Gemini](https://gemini.google.com/app/98fd6d8bb02911b3)

<a id="2"></a>[2] [Git Confused Me for Years Until I Found This Simple Guide, The Unwritten Algorithm, 2025](https://medium.com/lets-code-future/git-confused-me-for-years-until-i-found-this-simple-guide-a45223bebb40)

