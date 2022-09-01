Voici comment télécharger et lancer le conteneur qui permettra d'utiliser MVSNet. On suppose que l'on est dans un dossier qui s'appelle `ROOT`.

# Téléchargement du conteneur

ROMEO uniquement : `module load singularity/3`

```
singularity pull imvs_mvsnet.sif docker://rafrantz/imvs:mvsnet
```

# Téléchargement du code de MVSNet

```
git clone https://github.com/Stage-Reims-Multi-View-Stereo/MVSNet
```

Vous devez maintenant avoir les fichiers suivants dans `ROOT` :
```
ROOT/
    imvs_mvsnet.sif
    MVSNet/
        mvsnet/
        python3/
        [...]
```

# Lancer le shell du conteneur

Le conteneur ne contient **pas** de code, il contient seulement les dépendences. Il faudra monter le dépôt de MVSNet dans le conteneur.

Voir [Comment monter des répertoires dans Singularity ?](https://docs.sylabs.io/guides/3.0/user-guide/bind_paths_and_mounts.html)

En supposant que le dataset est situé dans `/scratch_p/$USER/revery`, et le modèle à entraîner sera dans `/scratch_p/$USER/model`, alors la commande suivante permet de lancer le conteneur avec ces deux dossiers montés respectivement dans `/data/revery` et `/data/model`. On montera aussi le dépôt MVSNet dans `/app` :

```
singularity shell --nv --cleanenv             \
  --bind /scratch_p/$USER/model:/data/model   \
  --bind /scratch_p/$USER/revery:/data/revery \
  --bind ./MVSNet:/app                        \
  --pwd /app/mvsnet                           \
  --no-home                                   \
  imvs_mvsnet.sif 
```

# Lancer MVSNet

Maintenant, on peut lancer les commandes habnituelles de MVSNet dans le shell, par exemple :

```
python2 train.py --train_revery --revery_data_root /data/revery/ --regularization '3DCNNs'                     \
     --max_w 512 --max_h 288 --max_d 128 --model_folder /data/model --log_folder /data/model/log --num_gpus 4  \
     --ckpt_step 80000 --noonline_augmentation --norefinement
```