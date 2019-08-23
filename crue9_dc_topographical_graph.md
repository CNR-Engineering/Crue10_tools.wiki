```
usage: write_cli_usage.py [-v] [--out_png OUT_PNG] [--out_svg OUT_SVG]
                          [--sep SEP]
                          fichier_dc

________________________________________________________________________________

@brief:
Générer un schéma topologique sous forme d'image png à partir d'un fichier dc (fichier de géométrie de Crue 9)

@info:
* il s'agit d'une vue schématique avec tous les noeuds et les branches du modèle (aucune information géographique)
* toutes les branches sont orientées de l'amont vers aval (mais certains types de branches ne devraient pas être orientées)
* la coloration dépent du type de branches et les casiers et noeuds ont des formes différentes
* les parties commentées ou shunter (par un GOTO) sont ignorées
* Les noms des branches et noeuds sont écrits en masjuscules
* les mots-clés (BRANCHE et GOTO) peuvent être indifférement en minuscules ou en majuscules.
* l'espacement est réglable avec l'option `--sep`

@warnings:
L'image de sortie est écrasée si elle existe
________________________________________________________________________________

~> Positional and compulsory arguments:
  fichier_dc         fichier d'entrée dc (format géométrie Crue9)

~> Optional arguments:
  -v, --verbose      increase output verbosity (default: False)
  --out_png OUT_PNG  fichier de sortie au format png (default: None)
  --out_svg OUT_SVG  fichier de sortie au format svg (default: None)
  --sep SEP          ratio pour modifier l'espacement (par ex. 0.5 ou 2) [1
                     par défaut] (default: 1)
```

