Lire la [page principale de la documentation MVSNet](https://github.com/Stage-Reims-Multi-View-Stereo/MVSNet).

# Entraînement

Les options suivantes ont été ajoutées pour le dataset ReVeRY : `--train_revery --revery_data_root REVERY_DATA_ROOT` où `REVERY_DATA_ROOT` est le dossier qui contient ReVeRY.

Le dossier `REVERY_DATA_ROOT` doit être structuré de la façon suivante.

- Un fichier `training_list.txt` qui contient la liste des scènes d'entraînement (un nom de répertoire par ligne).
- Un répertoire `cams/` qui contient les fichiers de caméra et qui contient le fichier `pair.txt`
- Chaque répertoire de scène contenant les sous-répertoires `rendered_depth_maps/` et `images/`.

Des scripts ont été fournis qui permettent de générer tous ces fichiers.

Voir : [Adaptation du dataset ReVeRY](ReVeRY).

# Visualisation

Les résultats sont visibles après test dans le notebook `python3/test/Vizualization.ipynb`. Il faudra indiquer le chemin de la scène dans le notebook.

La SSIM et la RMSE peuvent être calculés après test dans le notebook `python3/test/Stats.ipynb`. Il faudra indiquer le chemin de la scène dans le notebook.

Note : vérifier bien que les prérequis Python 3 sont installés.