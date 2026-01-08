[documentation hpc](https://hpc.pages.unistra.fr/doc/slurm)

# Connection à hpc  
dans une shell taper 
ssh hpc-login.u-strasbg.fr
ou 
ssh -X hpc-login.u-strasbg.fr 
pour avoir accès à gedit par exemple.

# pour éditer des fichier sur hpc
* les éditer en local puis transférer par scp (winscp, etc.)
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
* squeue -u mtakouts


# pour lancer un calcul
* se placer dans le répertoire où il y a ton script python 
* créer le script de lancement (script.sh)

Exemple de script de lancement
---------------------------------------
>#!/bin/bash                                                                                                                                                                                                                                                   
>#SBATCH -p publicgpu        # partition choisie pour le calcul                                                                                                                                                                                                                                  
>#SBATCH -N 1                                                                                                                                                                                                                                                  
>#SBATCH --exclusive                                                                                                                                                                                                                                           
>#SBATCH --gres=gpu:4                                                                                                                                                                                                                                          
>#SBATCH --constraint=gpudp                                                                                                                                                                                                                                    
>#SBATCH -t 1-00:00:00                                                                                                                                                                                                                                         

>module load python             # permet de charger python
>\# On active simplement l'environnement créé précédemment                                                                                                                                                                                                      
>cd
>source venv/ATOMOD_gpu/bin/activate
>cd workdir/ATOMOD

>python Stand_Alone_ATOMOD.py   # ta commande

-----------------------------------------------

* sbatch --job-name "nom du calcul" script.sh  



# pour annuler un calcul en cours
* scancel JOBID