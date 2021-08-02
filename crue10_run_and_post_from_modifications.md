```
usage: crue10_run_and_post_from_modifications.py [-v] [--random_run_ids]
                          etu_path inputs_json calc_name outputs_csv

________________________________________________________________________________

Lance et exploite une simulation Crue10.

crue10_run_and_post_from_modifications.py etude.etu.xml inputs.csv outputs.csv
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path          chemin vers l'étude Crue10 à lire (fichier etu.xml)
  inputs_json       fichier JSON d'entrée contenant les modifications à
                    appliquer
  calc_name         nom du calcul permanent ou transitoire (si transitoire
                    alors prend le max temporel)
  outputs_csv       fichier CSV de sortie

~> Arguments optionnels:
  -v, --verbose     rendre le script plus verbeux (mode debug) (default:
                    False)
  --random_run_ids  nom de Run aléatoire (21 caractères alphanumériques)
                    (default: False)
```

