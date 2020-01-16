```
usage: crue10_model_extract_shp.py [-v] [--shp_sections SHP_SECTIONS]
                          [--shp_limits SHP_LIMITS]
                          etu_path mo_name

________________________________________________________________________________

Exporter la géométrie d'un modèle Crue10 en shp
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path              chemin vers l'étude Crue10 à lire (fichier etu.xml)
  mo_name               nom du modèle (avec le preffixe Mo_)

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)

~> Fichiers de sortie:
  --shp_sections SHP_SECTIONS
                        fichier shp avec les sections de type SectionProfil)
                        (default: None)
  --shp_limits SHP_LIMITS
                        fichier shp avec les limites de lits numérotées (pour
                        chaque branche) (default: None)
```

