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

| Module | Rôle |
| --- | --- |
| **rdinput** | Lit le fichier `feff.inp` et vérifie les erreurs. |
| **pot** | Calcule les potentiels de diffusion des atomes. |
| **xsph** | Calcule les déphasages (phase shifts). |
| **fms** | (Optionnel) Diffusion multiple complète pour le XANES. |
| **path** | Calcule les chemins de diffusion des électrons. |
| **genfmt** | Calcule les paramètres de diffusion pour chaque chemin. |
| **ff2x** | Combine tout pour générer le spectre final (`chi.dat` ou `xmu.dat`). |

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