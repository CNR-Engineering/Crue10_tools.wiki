```
usage: crue10_model_topographical_graph.py [-v] [--sep SEP] [--prog {dot,neato,fdp,sfdp}]
                          etu_path mo_name out_files [out_files ...]

________________________________________________________________________________

@brief:
Générer un schéma topologique sous forme d'image png/svg
à partir d'un modèle d'une étude Crue10

@warnings:
Les fichiers de sortie sont écrasés s'ils existent
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  etu_path              fichier d'entrée etu.xml
  mo_name               nom du modèle
  out_files             fichier(s) de sortie (formats possibles: png, svg,
                        dot)

~> Arguments optionnels:
  -v, --verbose         rendre le script plus verbeux (mode debug) (default:
                        False)
  --sep SEP             ratio pour modifier l'espacement (par ex. 0.5 ou 2)
                        (default: 0.8)
  --prog {dot,neato,fdp,sfdp}
                        outil de rendu (default: dot)
```

