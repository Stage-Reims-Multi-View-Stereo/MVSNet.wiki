- Eviter de vérifier l'existence des fichiers (`os.path.exists`) du dataset dans la fonction `gen_revery_path()`. Vérifier à l'avance que les fichiers existent. Sinon cela prend trop de temps à vérifier que chaque fichier existe.

Depuis Singularity, fonctionne : 
```
python2 train.py --train_revery --revery_data_root /data/revery/ --regularization '3DCNNs' --max_w 512 --max_h 288 --max_d 128 --model_folder /data/trained_models/foo/ --num_gpus 4
```

