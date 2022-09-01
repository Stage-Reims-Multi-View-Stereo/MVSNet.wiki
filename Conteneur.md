Voici comment télécharger et exécuter le conteneur qui permettra d'exécuter MVSNet. On suppose que l'on est dans un dossier qui s'appelle `ROOT`.

# Téléchargement du conteneur

```
singularity pull imvs_mvsnet.sif docker://rafrantz/imvs:mvsnet
```

# Téléchargement du code de MVSNet

```
git clone https://github.com/Stage-Reims-Multi-View-Stereo/MVSNet
```

Normalement, vous devez maintenant avoir les fichiers suivants dans `ROOT` :
```
ROOT/
    imvs_mvsnet.sif
    MVSNet/
        mvsnet/
        python3/
        [...]
```

# Exécution du conteneur

Le conteneur ne contient **pas** de code, il contient seulement les dépendences. Il faudra monter le dépôt de MVSNet dans le conteneur.

=> [Comment monter des fichiers dans Singularity ?](https://docs.sylabs.io/guides/3.0/user-guide/bind_paths_and_mounts.html)