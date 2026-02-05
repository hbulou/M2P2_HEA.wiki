Bien sûr ! La **méthode multislice** est la technique numérique de référence pour simuler la propagation d’une onde d’électrons à travers un échantillon dans la microscopie électronique en transmission (MET/TEM, ou STEM). Elle est largement utilisée pour générer des images et des motifs de diffraction réalistes. Voici une description détaillée :

---

## 1. Idée de base

Un électron à haute énergie (100–300 keV typiquement) interagit fortement avec la matière. Pour modéliser cette interaction, on représente :

* **L’onde électronique incidente** comme une onde plane ou focalisée (en STEM, sonde de type Gaussienne/Airy).
* **L’échantillon** comme une série de couches minces ("tranches" ou *slices*) dans la direction de propagation du faisceau (axe (z)).
* La propagation se fait **slice par slice** : on calcule d’abord comment l’onde est modifiée par l’interaction avec une tranche d’épaisseur (\Delta z), puis comment elle se propage librement jusqu’à la tranche suivante, et ainsi de suite.

C’est une approche de type *split-operator* appliquée à l’équation de Schrödinger paraxiale.

---

## 2. Approximations de départ

* **Équation de Schrödinger paraxiale** :
  Comme l’électron a une grande vitesse, on suppose que son mouvement est principalement le long de (z). L’équation d’onde est réduite à une équation de type paraxial (analogue à l’optique).
* **Potentiel électrostatique projeté** :
  L’interaction électron–atome est décrite par le potentiel électrostatique des noyaux et électrons de l’échantillon. Celui-ci est projeté dans chaque tranche.
* **Slice thin enough** : chaque tranche doit être assez fine pour que le potentiel puisse être considéré constant dans l’épaisseur (\Delta z).

---

## 3. Algorithme multislice

On considère l’onde électronique (\psi(x,y,z)).

### Étape 1 – Découpage du cristal

L’échantillon est divisé en (N) tranches d’épaisseur (\Delta z), dans la direction (z). Pour chaque tranche (n), on calcule le potentiel projeté :
[
V_n(x,y) = \int_{z_n}^{z_n + \Delta z} V(x,y,z), dz
]

### Étape 2 – Transmission (interaction avec la tranche)

Lorsque l’onde rencontre la tranche (n), elle est multipliée par une **fonction de transmission** :
[
\psi'(x,y,z_n) = \psi(x,y,z_n) , \exp\left[; i\sigma V_n(x,y) ;\right]
]
où :

* (\sigma) est la constante d’interaction électron–matière, dépendant de l’énergie de l’électron.

### Étape 3 – Propagation libre entre les tranches

L’onde est ensuite propagée dans le vide (d’épaisseur (\Delta z)) par un opérateur de propagation libre :
[
\psi(x,y,z_{n+1}) = \mathcal{F}^{-1} \left{ \mathcal{F}[\psi'(x,y,z_n)] ,
\exp\left[ - i \pi \lambda \Delta z (k_x^2 + k_y^2) \right] \right}
]
où :

* (\lambda) est la longueur d’onde relativiste de l’électron,
* (k_x, k_y) sont les coordonnées réciproques,
* (\mathcal{F}) désigne la transformée de Fourier.

### Étape 4 – Répétition

On répète transmission + propagation pour toutes les tranches successives jusqu’à la sortie de l’échantillon.

---

## 4. Formation de l’image

* **TEM conventionnel** : après avoir obtenu l’onde de sortie (\psi(x,y,z_{final})), on applique l’effet de la lentille objective (aberrations, diaphragme) et on calcule l’intensité (I(x,y) = |\psi|^2).
* **STEM** : on répète la simulation pour une sonde focalisée positionnée en différents points de l’échantillon. On calcule ensuite la fonction de transfert du détecteur (BF, ADF, HAADF, etc.).

---

## 5. Points importants et raffinements

* **Épaisseur des tranches** : doit être choisie en fonction de la résolution spatiale et de l’énergie de l’électron (typiquement 1–2 Å).
* **Facteur de Debye–Waller** : introduit pour prendre en compte les vibrations thermiques.
* **Absorption inélastique** : souvent modélisée de manière phénoménologique par un potentiel imaginaire.
* **Méthodes avancées** : variantes comme le *frozen phonon multislice* pour inclure les effets thermiques et inélastiques de façon plus réaliste.

---

## 6. Résumé intuitif

On peut voir la méthode multislice comme :

1. Découper l’échantillon en fines tranches.
2. À chaque tranche, appliquer une **phase locale** due au potentiel électrostatique.
3. Propager l’onde librement entre les tranches par transformée de Fourier.
4. Répéter jusqu’à la sortie, puis former l’image en appliquant les conditions optiques du microscope.

C’est une méthode **rapide, stable et adaptée aux échantillons épais** (quelques dizaines de nm), contrairement à des approches comme la théorie de la diffusion dynamique de Bethe qui devient lourde.

---

👉 Veux-tu que je prépare aussi un **schéma visuel** (avec slices, onde incidente, propagation et sortie) pour mieux illustrer le processus ?
