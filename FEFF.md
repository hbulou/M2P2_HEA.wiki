



# Qu'est ce que FEFF

[FEFF](https://feff.phys.washington.edu/feffproject-feff.html) est un **code scientifique** très utilisé en physique de la matière condensée, chimie et science des matériaux pour simuler les **spectres d’absorption des rayons X** et d’autres propriétés électroniques locales.

### ✅ **En bref**

**FEFF** est un logiciel ab initio basé sur la théorie des multiples diffusions qui permet de calculer :

* **EXAFS** (*Extended X-ray Absorption Fine Structure*)
* **XANES** (*X-ray Absorption Near Edge Structure*)
* **ELNES** (structure fine dans les pertes d’énergie électroniques)
* **Spectres X-ray emission / X-ray scattering**
* **Densité d’états locale (LDOS)**
* **Fonctions de Green locales**

Il est largement utilisé en combinaison avec des expériences synchrotron (ligne EXAFS/XANES) pour interpréter la structure locale autour d’un atome absorbeur.

---

### 🔧 **Comment fonctionne FEFF ?**

* FEFF modélise la structure locale autour d'un atome (coordination, distances, disorder…).
* Il calcule comment un photoélectron interagit avec les atomes voisins via **diffusion multiple**.
* Le spectre EXAFS/XANES est ensuite reconstruit à partir de ces trajectoires de diffusion.

---

### 📌 **Principales entrées**

FEFF est basé sur un fichier de paramétrage `feff.inp` contenant des informations au sujet de:

* l’atome absorbeur (ex : Cu K-edge)
* les positions atomiques autour (coordonnées)
* le type de spectre souhaité (`EXAFS`, `XANES`, etc.)

---

### 📌 **Sorties**

FEFF génère :

* `chi(k)` (oscillations EXAFS)
* spectres XANES
* facteurs de diffusion
* distances effectives, amplitudes et phases
* contributions de chemins de diffusion individuels

---

### 🎯 **À quoi ça sert ?**

FEFF est essentiel pour :

* déterminer la **structure locale** dans des matériaux amorphes ou nanostructurés
* analyser les spectres synchrotron
* simuler EXAFS avant expérimentation
* assister l’interprétation des cartes XANES / images XAFS microscopiques






# Exécution de **FEFF** 



## 1. Préparation du fichier d'entrée (`feff.inp`)

Le cœur de FEFF est le fichier **`feff.inp`**. C'est un fichier texte contenant les coordonnées atomiques et les paramètres de calcul (potentiels, chemins de diffusion, etc.).

* Si vous avez déjà un fichier `.inp`, placez-le dans le dossier où vous souhaitez travailler.
* Assurez-vous que le fichier est bien nommé exactement `feff.inp` (en minuscules), car l'exécutable cherche ce nom par défaut.

## 2. Exécution via le Terminal (Ligne de commande)

Selon votre système d'exploitation (Linux, macOS ou Windows), la procédure est similaire :

1. **Ouvrez votre terminal** (ou l'invite de commande CMD/PowerShell sous Windows).
2. **Naviguez vers le dossier** contenant votre fichier `feff.inp` :
`cd chemin/vers/votre/dossier`
3. **Lancez l'exécutable FEFF**. Le nom de la commande dépend de la version installée (ex: `feff8`, `feff9`, `feff10` ou `feff8l`) :
* Sous Linux/Mac : `./feff` (ou le nom exact du binaire dans votre PATH).
* Sous Windows : `feff.exe`



## 3. Comprendre les étapes de calcul

FEFF ne s'exécute pas d'un seul bloc ; il passe par plusieurs modules successifs. Si vous lancez l'exécutable principal, il appelle généralement ces modules dans l'ordre :

| Module       | Rôle                                                 |
| ---          | ---                                                  |
| **rdinp**    | **ReadDINP** Lit le fichier `feff.inp` et vérifie les erreurs.  Divers fichiers d'entrée intermédiaires sont écrits |
| **atomic**   | Les potentiels de recouvrement atomique (Mattheiss) sont calculés. |
| **dmdw**     | **Dynamical Matrix to Debye-Waller** - Les facteurs de Debye-Waller ab initio sont calculés si la matrice dynamique est fournie.|
| **pot**      | Calcule les potentiels de diffusion des atomes. Les potentiels de diffusion sont calculés de manière auto-cohérente à l'aide d'une boucle SCF automatisée. Les énergies absolues sont estimées. |
| **opconsat** | Certaines données intermédiaires sont écrites dans un fichier. |
| **screen**   | L'[écrantage RPA](https://github.com/hbulou/M2P2_HEA/wiki/L'%C3%A9crantage-RPA-(Random-Phase-Approximation)) est utilisé pour calculer le potentiel du trou central.|
| **xsph**     | **Cross-Section and PHase** - Calcule les déphasages (phase shifts). Les déphasages de diffusion, les éléments de matrice dipolaire et la section efficace des rayons X sont calculés.|
| **fms**      | **Full Multiple Scattering** (Optionnel) Diffusion multiple complète pour le XANES. Des calculs complets de diffusion multiple XANES/ELNES sont effectués pour obtenir la fonction de Green complète pour une taille de cluster spécifiée.|
| **mkgtr**    | Les éléments pertinents de la fonction de Green du FMS sont tracés et multipliés par les éléments de la matrice. |
| **path**     | Calcule les chemins de diffusion des électrons. Les principaux chemins de diffusion multiple pour le cluster sont énumérés. |
| **genfmt**   | ** general-path F-matrix calculation** - Les amplitudes de diffusion effectives $f_{eff}$ et les autres paramètres XAFS sont calculés pour chaque chemin de diffusion. Calcule les paramètres de diffusion pour chaque chemin. |
| **ff2x**     | **scattering amplitude to χ** Combine tout pour générer le spectre final (`chi.dat` ou `xmu.dat`). Les paramètres XAFS d'un ou plusieurs trajets sont combinés pour calculer un spectre XAFS ou XANES total.|
| **sfconv**   | Les fichiers de sortie XAS réguliers (par exemple « xmu.dat ») sont convolués avec une fonction spectrale à plusieurs corps pour inclure les effets à plusieurs corps. |
| **compton**  | Le spectre Compton est calculé. |
| **eels**     | Le spectre de perte d'énergie des électrons est calculé. |
| **ldos**     | La densité d'états projetée sur le moment angulaire est calculée. |


<img width="463" height="456" alt="image" src="https://github.com/user-attachments/assets/b13cafdd-bac6-46ba-8645-f9b5d15cfdcd" />
Organigramme fonctionnel du programme FEFF


<img width="548" height="483" alt="image" src="https://github.com/user-attachments/assets/30628269-9ed8-4f24-9a5c-73b339306e5f" />
Organigramme du programme FEFF présentant tous les sous-modules ainsi que certains des fichiers d'entrée et de sortie les plus importants. De nombreux autres fichiers sont produits par le programme FEFF en fonction du type de spectre et des options sélectionnées.
---

## 4. Alternatives à FEFF

Si vous cherchez une manière moins austère ou intégrée pour préparer vos fichiers  vous pouvez utiliser :

* **JFEFF :** l'interface graphique JFEFF est un environnement convivial pour le code FEFF9, qui calcule les propriétés spectroscopiques et matérielles des molécules et des cristaux. Elle est largement utilisée dans les communautés de la spectroscopie d'absorption des rayons X et de la spectroscopie de perte d'énergie des électrons. 
* **[Artemis (Demeter)](https://bruceravel.github.io/demeter/documents/Artemis/index.html) :** Très populaire, il possède une interface plus intuitive pour configurer FEFF et analyser les données EXAFS.
* **[Larch](https://xraypy.github.io/xraylarch/) :** Une bibliothèque Python puissante qui permet d'automatiser des calculs FEFF via des scripts.
* **Scripts Python :** Beaucoup de chercheurs utilisent des scripts pour modifier les coordonnées dans `feff.inp` et lancer le binaire en boucle pour des tests de sensibilité.

---

**Conseil utile :** Si l'exécution échoue, vérifiez le fichier `feff.log` ou `error.log` qui sera généré dans le dossier. Il contient précisément la ligne du fichier `feff.inp` qui pose problème.

# Guide pour l'écriture d'un fichier feff.inp


Pour rédiger un fichier `feff.inp` pour une nanoparticule de Rh-Ir à partir de votre fichier `RhIr.xyz`, vous devez suivre une structure spécifique. Étant donné qu'il s'agit d'un système bimétallique avec des atomes dans des environnements locaux différents, vous devrez générer **autant de fichiers d'entrée distincts qua d'atomes dans des environnements différents** : un avec le Rhodium comme atome absorbeur et un autre avec l'Iridium.

Voici la démarche et un modèle de fichier que vous pouvez adapter :

### 1. Pré-requis : Extraire les coordonnées

FEFF a besoin des coordonnées en Angströms relatives à l'atome absorbeur (qui doit être à `0 0 0`).

* **Action :** Pour chaque atome absorbeur cible (un Rh ou un Ir spécifique dans votre nanoparticule), vous devez soustraire ses coordonnées  à tous les autres atomes du fichier `.xyz`.

### 2. Modèle de fichier `feff.inp` (Exemple pour le Rhodium)

```text
TITLE Nanoparticule Rh-Ir - Atome absorbeur : Rh

* 1. CONTRÔLE ET POTENTIELS
HOLE      4   1.0   * 4 = Seuil K du Rhodium (env. 23220 eV)
CONTROL   1 1 1 1 1 1
PRINT     0 0 0 0 0 3

* 2. PARAMÈTRES EXAFS
EXAFS     20.0      * Énergie max en k
S02       0.9       * Facteur de réduction d'amplitude (typique 0.8-1.0)

* 3. DÉFINITION DES POTENTIELS (IPOT)
* ipot   Z      tag
POTENTIALS
   0    45      Rh    (Atome absorbeur)
   1    45      Rh    (Atome environnement)
   2    77      Ir    (Atome environnement)

* 4. LISTE DES ATOMES (ATOMS)
* x          y          z        ipot   tag   distance
ATOMS
 0.00000    0.00000    0.00000    0    Rh    0.000 (Absorbeur)
 [Coller ici vos coordonnées relatives extraites du fichier .xyz]
 2.68000    1.55000    0.00000    1    Rh    2.712
 1.34000    0.77500    2.20000    2    Ir    2.695
 ...
END

```

### 3. Adaptations spécifiques pour votre cas

#### Pour le calcul au seuil de l'Iridium (Ir) :

* Changez `HOLE 4` en `HOLE 4` (Seuil K, env. 76111 eV) ou `HOLE 3` (Seuil L3, env. 11215 eV), selon votre expérience.
* Dans la section `POTENTIALS`, l'atome central (ipot 0) doit devenir `77` (Ir).
* Assurez-vous que l'atome à `0 0 0` dans la liste `ATOMS` est bien un Iridium.

#### Paramètres importants à ajuster :

* **`RMAX` :** Si vous voulez limiter le calcul à une certaine distance (ex: 6.0 Å), ajoutez la ligne `RMAX 6.0`.
* **`SCF` :** Pour une nanoparticule, il est souvent préférable de calculer le potentiel de manière auto-cohérente. Ajoutez `SCF 4.0` (rayon de 4 Å pour le calcul du potentiel).

### Comment procéder sans JFEFF ?

1. **Script de conversion :** Utilisez un petit script (Python ou Excel) pour transformer votre `RhIr.xyz` en format `ATOMS` (soustraire les coordonnées de l'absorbeur et attribuer le bon `ipot`).
2. **Lancement :** Placez le binaire `feff` dans le dossier avec votre `feff.inp` et lancez-le en ligne de commande : `./feff`.
3. **Résultat :** Le fichier `chi.dat` contiendra le signal EXAFS  calculé.

**Note :** Si votre nanoparticule contient beaucoup d'atomes, le calcul de tous les chemins de diffusion peut être long. Il est courant de faire la moyenne des calculs sur plusieurs atomes absorbeurs différents (ceux au centre vs ceux en surface) pour obtenir un spectre représentatif de l'échantillon réel.