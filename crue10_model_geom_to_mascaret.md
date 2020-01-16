```
usage: crue10_model_geom_to_mascaret.py [-v] etu_path mo_name georef_path

________________________________________________________________________________

Convertir la géométrie d'un modèle Crue10 au format Mascaret (geo/georef)

TODO: Les transformations suivantes restent à faire :
- Conversion des branches PdC en SaintVenant
- Fusion de branches consécutives
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path       chemin vers l'étude Crue10 à lire (fichier etu.xml)
  mo_name        nom du modèle (avec le preffixe Mo_)
  georef_path    chemin vers le fichier de géométrie Mascaret à écrire
                 (extension .georef)

~> Arguments optionnels:
  -v, --verbose  rendre le script plus verbeux (mode debug) (default: False)
```

