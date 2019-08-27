```
usage: crue10_merge_models.py [-v]
                          [--etu_path_list ETU_PATH_LIST [ETU_PATH_LIST ...]]
                          [--mo_name_list MO_NAME_LIST [MO_NAME_LIST ...]]
                          [--suffix_list SUFFIX_LIST [SUFFIX_LIST ...]]
                          etu_path_out out_name

________________________________________________________________________________

Écriture dans un unique modèle Crue10 (dans une étude vierge avec ce modèle)
à partir de modèles de différentes études.

La liste des suffixes permet de renommer les lois de frottement pour éviter les conflits

TODO: Copy initial conditions!
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path_out          chemin vers l'étude à écrire
  out_name              nom générique pour les scénario, modèle et sous-modèle
                        (sans le suffixe)

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)
  --etu_path_list ETU_PATH_LIST [ETU_PATH_LIST ...]
                        liste des chemins vers les fichiers etu.xml (default:
                        None)
  --mo_name_list MO_NAME_LIST [MO_NAME_LIST ...]
                        liste des noms les modèles (default: None)
  --suffix_list SUFFIX_LIST [SUFFIX_LIST ...]
                        liste des suffixes à ajouter (default: None)
```

