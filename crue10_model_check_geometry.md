```
usage: crue10_model_check_geometry.py [-v] etu_path mo_name

________________________________________________________________________________

# Résumé
Vérifier la géométrie d'un modèle

# Détails
L'outil liste les problèmes potentiels en vérifiant les points suivants :
* branches de type orifice : PCS amont/aval plus profonds que le radier de l'ouvrage
* branches de type Strickler : PCS amont/aval plus profonds que le fond des profils amont/aval
* branches de type seuil : PCS amont/aval plus profonds que le plus bas de éléments de seuil
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path       chemin vers l'étude Crue10 à lire (fichier etu.xml)
  mo_name        nom du modèle (avec le preffixe Mo_)

~> Arguments optionnels:
  -v, --verbose  rendre le script plus verbeux (mode debug) (default: False)
```

