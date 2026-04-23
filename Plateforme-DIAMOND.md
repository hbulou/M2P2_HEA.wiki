outils : [dbdiagram.io](https://dbdiagram.io/d/M2P2_HEA-69ba688f78c6c4bc7a102a04)

Dans le cadre du programme national français PEPR DIADEM (Dispositifs Intégrés pour l'Accélération du Déploiement de Matériaux Émergents), la plateforme DIAMOND est l'infrastructure numérique centrale.

Son nom est l'acronyme de : Bases de **D**onnées, outils d'**I**ntelligence **A**rtificielle, de **M**odélisation et d'**O**ptimisatio**N** pour le **D**esign numérique de matériaux.

# Quel est son rôle ?
L'objectif principal est d'accélérer la découverte et la mise au point de nouveaux matériaux (plus durables, moins toxiques) en utilisant l'intelligence artificielle et la simulation numérique, plutôt que de se reposer uniquement sur des essais expérimentaux longs et coûteux.
Traditionnellement, créer un nouveau matériau prend 15 à 20 ans. Avec une plateforme comme DIAMOND, le projet DIADEM ambitionne de diviser ce temps par deux ou trois en créant une boucle vertueuse entre :
* Synthèse et caractérisation rapide des matériaux.
* Simulation numérique intensive.
* Apprentissage automatique (Machine Learning) pour prédire les meilleures combinaisons possibles.


La plateforme DIAMOND se divise en deux composantes majeures :
## 1. DIAMOND-DM (Data Management)
C'est le "cerveau" de stockage et d'organisation des données.

**Fonction** : Gérer, stocker et partager les données issues de la recherche (expériences et simulations).

**Spécificité** : Elle permet de structurer les données avec des métadonnées précises pour que les chercheurs puissent lier, par exemple, le procédé de fabrication d'un échantillon à ses caractéristiques physiques finales.

**Localisation** : Hébergée sur le cloud du TGCC (Très Grand Centre de calcul du CEA).

## 2. DIAMOND-CW (Codes et Workflows)
C'est la boîte à outils logicielle pour le calcul.

**Fonction** : Fournir des codes de simulation à différentes échelles (atomique, structure électronique, éléments finis) et des "workflows" (chaînes de calcul automatisées).

**Intégration de l'IA** : Elle inclut des outils d'IA pour analyser les résultats de simulation à haut débit et optimiser le design des matériaux.

**Localisation** : Déployée au mésocentre de calcul GRICAD à Grenoble.

# Comment contribuer à la plateforme DIAMOND ?

La contribution à la plateforme DIAMOND s'inscrit dans une démarche de science ouverte et collaborative.

Principaux leviers pour contribuer :

## 1. Partager des Codes et des Workflows (DIAMOND-CW)
La plateforme encourage les chercheurs à mettre à disposition leurs outils de simulation ou d'IA.

* **Conteneurisation** : Pour être intégrés, les codes doivent idéalement être packagés via Apptainer (anciennement Singularity) ou Guix. Cela garantit que n'importe quel autre chercheur pourra exécuter votre code sans problème de compatibilité.
* **Support technique** : L'équipe DIAMOND (basée au mésocentre GRICAD à Grenoble) peut vous accompagner pour "professionnaliser" votre code, c'est-à-dire l'optimiser pour qu'il soit réutilisable par la communauté.
* **Open Source** : La priorité est donnée aux outils open source pour favoriser la transparence des résultats scientifiques.

## 2. Alimenter la base de données (DIAMOND-DM)
Vous pouvez contribuer en partageant les résultats de vos expériences ou de vos simulations.

* **Structuration** : La plateforme ne stocke pas de simples fichiers "vrac". Vous devez utiliser les outils fournis par DIAMOND-DM pour définir la sémantique de vos données (ex: lier précisément la température de cuisson à la dureté finale du matériau).
* **Hébergement sécurisé** : Les données sont stockées sur le cloud du TGCC (CEA), garantissant leur pérennité et leur accessibilité sécurisée.

|Type de contribution|	Outil cible |  	Action concrète                                       |
|--------------------|--------------|---------------------------------------------------------|
|Logicielle	     |DIAMOND-CW    |	Créer un conteneur Apptainer de votre algorithme.     |
|Données	     |DIAMOND-DM    |	Structurer vos résultats avec les templates du projet.|

# Alimenter la base de données (DIAMOND-DM)

La plateforme DIAMOND-DM, dédiée à la gestion des données (Data Management) au sein du projet DIADEM, s'appuie sur des standards et des outils spécifiques pour garantir que les données soient "FAIR" (Faciles à trouver, Accessibles, Interopérables, Réutilisables).

Pour définir la sémantique des données, DIAMOND-DM fournit principalement les outils et cadres suivants :

## Les outils
### 1. Ontologies et Vocabulaires Contrôlés
C'est le cœur de la sémantique dans DIAMOND. La plateforme utilise des ontologies pour que chaque donnée (ex: une température, une structure cristalline) soit décrite par un concept universel et non par un simple mot-clé ambigu.

* EMMO (Elementary Multiperspective Material Ontology) : DIAMOND s'aligne souvent sur cette ontologie européenne de référence pour les matériaux.
* Ontologies spécifiques : Des vocabulaires propres à DIADEM sont développés pour couvrir les spécificités des matériaux émergents (polymères, alliages, matériaux quantiques).

### 2. Schémas de Métadonnées Standardisés
DIAMOND-DM propose des templates (modèles) de métadonnées que les chercheurs doivent remplir lors du dépôt de leurs données.

Ces schémas permettent de lier les données expérimentales (provenant par exemple des équipements de l'IPCMS) aux données de simulation.

Ils incluent des informations sur la provenance (qui a fait la mesure ? quand ? avec quel appareil ?) et les paramètres de traitement.

### 3. Outils d'Indexation et de Sémantisation
La plateforme intègre des services pour transformer des données "brutes" en données "sémantiques" :

* Parseurs automatisés : Des outils capables d'extraire des informations sémantiques directement à partir des fichiers de sortie des instruments de mesure ou des codes de calcul.
* Interfaces de curation : Des outils permettant aux chercheurs de valider ou de corriger manuellement les métadonnées pour s'assurer que le contexte scientifique est bien préservé.

### 4. Liens avec les Identifiants Pérennes (PID)
Pour que la sémantique soit robuste, DIAMOND-DM utilise :

* Des DOI (Digital Object Identifiers) pour les jeux de données.
* Des ORCID pour les contributeurs.
* Des identifiants uniques pour les équipements de laboratoire, permettant de relier sémantiquement une donnée à la machine qui l'a produite.

## Accéder aux outils
Les schémas sémantiques complets (fichiers JSON ou templates Excel) ne sont généralement pas en accès libre sur le web public mais sont disponibles pour les membres des laboratoires partenaires (dont l'IPCMS) via les canaux suivants :

* Le portail DIAMOND (GitHub) : La documentation technique et certains schémas de workflows sont hébergés sur [diamond-diadem.github.io](https://diamond-diadem.github.io/).

* L'instance DIAMOND-DM (Cloud TGCC) : Une fois connecté avec vos identifiants institutionnels, vous avez accès aux "fiches types" pour la saisie des données.

* Les Responsables de Plateforme :
