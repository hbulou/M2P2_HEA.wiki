Pour récupérer un dépôt GitHub sur votre ordinateur (ou sur une autre machine), on utilise l'opération de **clonage**. Cela crée une copie locale identique au projet distant, incluant tout l'historique des modifications.

Voici les différentes façons de procéder :

## 1. La méthode classique (SSH)

Puisque vous avez configuré votre **clé SSH** (ce qui est fortement recommandé), c'est la méthode la plus simple et la plus rapide.

1. Sur GitHub, allez sur la page de votre dépôt.
2. Cliquez sur le bouton vert **Code**.
3. Vérifiez que l'onglet **SSH** est sélectionné et copiez l'adresse (ex: `git@github.com:hbulou/ATOMOD.git`).
4. Dans votre terminal, placez-vous là où vous voulez mettre le projet et tapez :
```bash
git clone git@github.com:hbulou/ATOMOD.git

```



---

## 2. Si vous n'avez pas de clé SSH (HTTPS)

Si vous êtes sur un ordinateur tiers où votre clé n'est pas installée, utilisez l'adresse HTTPS :

```bash
git clone https://github.com/hbulou/ATOMOD.git

```

*Note : GitHub vous demandera alors votre nom d'utilisateur et votre **Personal Access Token** (pas votre mot de passe).*

---

## 3. Télécharger sans utiliser Git (Archive ZIP)

Si vous voulez juste les fichiers sans l'historique Git (pour une consultation rapide par exemple) :

1. Sur la page du dépôt, cliquez sur **Code**.
2. Cliquez sur **Download ZIP**.
3. Décompressez le fichier sur votre ordinateur.

---

## 4. Mettre à jour un dépôt déjà cloné

Si vous avez déjà cloné le dépôt il y a quelque temps et que vous voulez récupérer les dernières modifications faites sur GitHub (par exemple après avoir édité un fichier directement via l'interface web), utilisez :

```bash
git pull origin main

```

### Comprendre la différence entre Clone, Pull et Fetch

| Commande | Action |
| --- | --- |
| **`git clone`** | Télécharge le projet pour la **première fois**. |
| **`git pull`** | Récupère et **fusionne** les nouveautés du serveur dans votre travail actuel. |
| **`git fetch`** | Récupère les nouveautés du serveur mais **ne modifie pas** vos fichiers locaux (permet d'inspecter avant de fusionner). |

---

### Résumé des étapes pour vous

Si demain vous travaillez depuis un autre poste (au laboratoire par exemple) :

1. Vous installez votre clé SSH sur ce nouveau poste.
2. Vous faites `git clone git@github.com:hbulou/ATOMOD.git`.
3. Vous travaillez, vous faites vos `commit` et `push`.
4. De retour chez vous, sur votre `pc-hervecal`, vous faites simplement un `git pull` pour récupérer le travail fait au labo.

Souhaitez-vous que je vous explique comment gérer plusieurs versions en parallèle avec les "branches" ?