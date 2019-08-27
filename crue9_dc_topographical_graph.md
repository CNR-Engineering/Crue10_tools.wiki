```
usage: crue9_dc_topographical_graph.py [-v] [--sep SEP] [--prog {dot,neato,fdp,sfdp}]
                          fichier_dc out_files [out_files ...]

________________________________________________________________________________

@brief:
Générer un schéma topologique sous forme d'image png à partir d'un fichier dc
(fichier de géométrie de Crue 9)

@info:
* il s'agit d'une vue schématique avec tous les noeuds et les branches du modèle
    (aucune information géographique)
* toutes les branches sont orientées de l'amont vers aval
    (mais certains types de branches ne devraient pas être orientées)
* la coloration dépend du type de branches et les casiers et noeuds
    ont des formes différentes
* les parties commentées ou shunter (par un GOTO) sont ignorées
* Les noms des branches et noeuds sont écrits en masjuscules
* les mots-clés (BRANCHE et GOTO) peuvent être indifférement
    en minuscules ou en majuscules.
* l'espacement est réglable avec l'option `--sep`

@warnings:
L'image de sortie est écrasée si elle existe
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  fichier_dc            fichier d'entrée dc (format géométrie Crue9)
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

