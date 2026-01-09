# Créer un dépôt GitHub à partir d'un fichier local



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
</pre>
<pre>
2. Envoyer vos fichiers vers GitHub
   git push -u origin main
</pre>

[cf](https://gemini.google.com/app/98fd6d8bb02911b3)