```
usage: crue10_run.py [-v] [--sc_name SC_NAME] [--run_id RUN_ID]
                          [--exe_path EXE_PATH] [-f]
                          etu_path

________________________________________________________________________________

Lance un run Crue10 complet.
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path             chemin vers l'étude Crue10 à lire (fichier etu.xml)

~> Arguments optionnels:
  -v, --verbose        rendre le script plus verbeux (mode debug) (default:
                       False)
  --sc_name SC_NAME    nom du scénario (si absent alors le scénario courant
                       est considéré) (default: None)
  --run_id RUN_ID      nom du run (si absent alors il prend correspond à
                       l'horoàdatage du lancement) (default: None)
  --exe_path EXE_PATH  chemin vers l'exécutable Crue10 (default: None)
  -f, --force          écraser le run s'il existe déjà (default: False)
```

