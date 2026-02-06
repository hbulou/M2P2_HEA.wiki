[documentation hpc](https://hpc.pages.unistra.fr/doc/slurm)

# Connection à hpc  
dans une shell taper 
```bash
ssh mtakouts@hpc-login.u-strasbg.fr
```
ou 
```bash
ssh -X mtakouts@hpc-login.u-strasbg.fr 
```
pour avoir accès à gedit par exemple.

# pour éditer des fichiers sur hpc
* les éditer en local puis transférer par scp (winscp, filezilla, etc.)
* les éditer directement sur hpc
> * soit avec gedit si ssh -X
> * soit avec des éditeurs fonctionnant en shell comme emacs ou vi

# pour avoir la liste des calculs en cours et en attente
squeue
USER -> indique les noms des users ayant soumis des calculs
ST -> status en cours du calcul soumis
* R = ru : le calcul est en cours 
* PD = pending

JOBID = id du calcul   --> lorsque le calcul est lancé, les sorties du calcul sont écrites dans le fichier slurm-JOBID.out

# pour avoir la liste de tes calculs en cours et en attente
```bash
squeue -u mtakouts
```

# pour lancer un calcul
* se placer dans le répertoire où il y a ton script python 
* créer le script de lancement (script.sh)

Exemple de script de lancement (script.sh)
---------------------------------------
```bash
#!/bin/bash
#SBATCH -p publicgpu
#SBATCH -N 1
#SBATCH --exclusive
#SBATCH --gres=gpu:4
#SBATCH --constraint=gpudp
#SBATCH -t 1-00:00:00

module load python

# On active simplement l'environnement créé précédemment
cd
source venv/ATOMOD_gpu/bin/activate
cd workdir/ATOMOD

echo "Environnement chargé : $VIRTUAL_ENV"

# Force TF à ne pas tester tous les algos (évite le crash 5003)
export TF_CUDNN_USE_AUTOTUNE=0

# Gestion dynamique de la mémoire (évite les conflits d'allocation)
export TF_FORCE_GPU_ALLOW_GROWTH=true
python Stand_Alone_ATOMOD_CORRECTED.py
```

-----------------------------------------------
Ensuite, pour la soumission d'u job
```bash
sbatch --job-name "nom du calcul" script.sh  
```


# pour annuler un calcul en cours
```bash
scancel JOBID
```

# pour créer un environnement python
```bash
cd
module load python
python3 -m venv ATOMOD_gpu   # création de l'environnement - répertoire /home2020/home/ipcms/bulou/venv/ATOMOD_gpu
source venv/ATOMOD_gpu/bin/activate  # activation de l'environnement
pip install --upgrade pip 
pip install "tensorflow[and-cuda]==2.17.0"
pip install "numpy<2.0"
pip install opencv-python
```