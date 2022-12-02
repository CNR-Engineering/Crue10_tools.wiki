```
usage: crue10_merge_submodels.py [-v] --etu_path_list ETU_PATH_LIST
                          [ETU_PATH_LIST ...] --sm_name_list SM_NAME_LIST
                          [SM_NAME_LIST ...] --suffix_list SUFFIX_LIST
                          [SUFFIX_LIST ...]
                          output_folder

________________________________________________________________________________

Fusionner des sous-modèles dans un même sous-modèle
Pour l'instant, seules les lois de frottement sont suffixées
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  output_folder         nom du dossier de sortie

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)

~> Choix des sous-modèles à fusionner:
  --etu_path_list ETU_PATH_LIST [ETU_PATH_LIST ...]
                        liste des chemins vers des fichiers etu.xml (default:
                        None)
  --sm_name_list SM_NAME_LIST [SM_NAME_LIST ...]
                        liste des noms des sous-modèles (default: None)
  --suffix_list SUFFIX_LIST [SUFFIX_LIST ...]
                        liste des suffixes (default: None)
```

