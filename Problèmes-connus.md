- Eviter de vérifier l'existence des fichiers (`os.path.exists`) du dataset dans la fonction `gen_revery_path()`. Vérifier à l'avance que les fichiers existent. Sinon cela prend trop de temps à vérifier que chaque fichier existe.

- Arrêt à ~13k steps

Depuis Singularity, fonctionne : 
```
python2 train.py --train_revery --revery_data_root /data/revery/ --regularization '3DCNNs' --max_w 512 --max_h 288 --max_d 128 --model_folder /data/trained_models/foo/ --num_gpus 4
```

Depuis les scripts, ne fonctionne pas :
```
python2 train.py --max_w 512 --max_h 288 --max_d 128 --regularization 3DCNNs --log_folder /model/tf_log --model_folder /model/tf_model --num_gpus 4 --train_revery --revery_data_root /dataset --revery_cams_dir /model/cams
```

Depuis Singularity, fonctionne :
```
python2 train.py --train_revery --revery_data_root /data/revery/ --regularization '3DCNNs'  --max_w 512 --max_h 288 --max_d 128 --model_folder /data/trained_models/foo/ --num_gpus 4 --ckpt_step 80000 --noonline_augmentation --norefinement
```