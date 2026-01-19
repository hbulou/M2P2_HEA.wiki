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

