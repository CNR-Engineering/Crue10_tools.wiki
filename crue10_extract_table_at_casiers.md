```
usage: crue10_extract_table_at_casiers.py [-v] [--sc_name SC_NAME] [--run_id RUN_ID]
                          [--start_time START_TIME] [--end_time END_TIME]
                          etu_path calc_unsteady csv_path

________________________________________________________________________________

Extraire un tableau pour un Run en transitoire :
- zfond : point le plus bas du casier (issu de la géométrie des PCS)
- zmax : niveau maximum
- hmoy : hauteur moyenne maximum, calculée comme ratio Vol/Splan

Il faut que les variables Z, Vol et Splan soient disponibles aux casiers.
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path              chemin vers l'étude Crue10 à lire (fichier etu.xml)
  calc_unsteady         nom du calcul transitoire
  csv_path              chemin vers le fichier CSV de sortie

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)
  --sc_name SC_NAME     nom du scénario (avec le preffixe Sc_) (si absent
                        alors le scénario courant est pris) (default: None)
  --run_id RUN_ID       identifiant du Run à exploiter (si absent alors le
                        dernier Run est pris) (default: None)
  --start_time START_TIME
                        premier temps (en secondes) à considérer (default:
                        -inf)
  --end_time END_TIME   dernier temps (en secondes) à considérer (default:
                        inf)
```

