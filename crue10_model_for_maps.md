```
usage: crue10_model_for_maps.py [-v] [--nom_modele NOM_MODELE] [--bief BIEF]
                          [--auteurs AUTEURS] [--date DATE]
                          [--sm_buffer SM_BUFFER] [--mo_buffer MO_BUFFER]
                          [--dist_simplify DIST_SIMPLIFY]
                          etu_path mo_name out_folder

________________________________________________________________________________

Exporter les EMHs dans des fichiers shp pour CNR Maps
Les fichiers suivants sont créés :
- noeuds.shp
- casiers.shp
- branches.shp
- sections.shp
- sous-modeles.shp
- modele.shp

Remarques :
- Les EMHs inactives sont exportées
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path              chemin vers l'étude Crue10 à lire (fichier etu.xml)
  mo_name               nom du modèle (avec le preffixe Mo_)
  out_folder            chemin du dossier pour les fichiers shp de sortie

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)

~> Arguments pour écrire les méta-données:
  --nom_modele NOM_MODELE
                        nom du modèle (default: )
  --bief BIEF           bigramme du bief (default: )
  --auteurs AUTEURS     détails des auteurs (default: )
  --date DATE           date de valeur (format : JJ/MM/AAAA) (default: )

~> Arguments pour contrôler les polygone des sous-modèles et du modèle:
  --sm_buffer SM_BUFFER
                        distance de la zone tampon pour les sous-modèles (en
                        m) (default: 50.0)
  --mo_buffer MO_BUFFER
                        distance supplémentaire de la zone tampon pour le
                        modèle (en m) (default: 100.0)
  --dist_simplify DIST_SIMPLIFY
                        distance de simplification des polygones (en m)
                        (default: 5.0)
```

