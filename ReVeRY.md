# Adaptation du Dataset ReVeRY

Les scripts sont dans le dossier `MVSNet/python3/preprocessing`. On ce placera d'abord dans ce dossier.

Pour plus d'aide, lancer les scripts avec l'option `--help`.

Prévoir environ 200GB de d'espace disque.

On considère que le dataset ReVeRY original se trouve dans `REVERY_DATA_ROOT_ORIG`, et le dataset après préprocessing dans `REVERY_DATA_ROOT`.

`REVERY_DATA_ROOT_ORIG` doit contenir `029daxceaesg75nogqgqkupdepth1.png`, etc.

Si toutes les étapes suivante sont effectuées, Le dataset `REVERY_DATA_ROOT` pour être donné en entrée à MVSNet avec l'option `--train_revery --revery_data_root REVERY_DATA_ROOY`.

## Conversion des noms de fichiers

```
python3 gen_dir_structure.py -i REVERY_DATA_ROOT_ORIG -o REVERY_DATA_ROOT
```

## Conversion des cartes de disparité en cartes de profondeur

```bash
for f in $(find REVERY_DATA_ROOT -path '*/rendered_depth_maps/*.png'); do
    python3 disp2depth.py -i $f -o ${f%.*}.pfm -b 0.30 -f 60 -H 1080
done
```

**Note** : Cela peut prendre plusieurs heures !

## Génération du fichier `training_list.txt`

```
python3 split_dataset.py -i REVERY_DATA_ROOT -o REVERY_DATA_ROOT
```

Note : le répertoire `REVERY_DATA_ROOT` ne doit contenir que des répertoires qui contiennent des scènes pour que le script fonctionne, donc cette étape est à effectuer avant la génération du répertoire `cams/`.

## Génération des paramètres de caméra

```
python3 gen_cams_dir.py -o REVERY_DATA_ROOT/cams
```
