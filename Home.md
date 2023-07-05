Les scripts en ligne de commande (dossier `cli` des sources) sont documentés dans ce wiki.

https://github.com/CNR-Engineering/Crue10_tools

| Script        | Description   |
| ------------- | ------------- |
| [crue10_extract_table_at_casiers](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_extract_table_at_casiers) | Extraction d'un tableau synthétisant les résultats aux casiers d'un calcul transitoire Crue9 (pour carto EDD) |
| [crue10_merge_models](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_merge_models) | Regrouper les sous-modèles de plusieurs modèles (issus d'études différentes) dans une étude ne contenant qu'un seul scénario avec un seul modèle |
| [crue10_merge_submodels](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_merge_submodels) | Fusionner des sous-modèles dans un même sous-modèle |
| [crue10_model_check_geometry](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_model_check_geometry) | Vérifier la géométrie d'un modèle |
| [crue10_model_extract_shp](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_model_extract_shp) | Exporter la géométrie d'un modèle Crue10 en shp |
| [crue10_model_for_maps](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_model_for_maps) | Exporter les EMHs dans des fichiers shp pour CNR Maps (carte GéoGAMA-Crue) |
| [crue10_model_geom_to_mascaret](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_model_geom_to_mascaret) | Convertir la géométrie d'un modèle Crue10 au format Mascaret (geo/georef) |
| [crue10_model_topographical_graph](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_model_topographical_graph) | Génération d'un schéma topologique à partir d'un modèle Crue10 |
| [crue10_run](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_run) | Lance un run Crue10 complet |
| [crue10_run_and_post_from_modifications](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_run_and_post_from_modifications) | Lance et exploite une simulation Crue10 |
| [crue10_xsd_validator](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue10_xsd_validator) | Lancement de la validation XSD sur chaque fichier XML composant l'étude |
| [crue9_dc_topographical_graph](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue9_dc_topographical_graph) | Génération d'un schéma topologique à partir d'un fichier DC (Crue9) |
| [crue9_extract_table_at_casiers](https://github.com/CNR-Engineering/Crue10_tools/wiki/crue9_extract_table_at_casiers) | Extraction d'un tableau synthétisant les résultats aux casiers d'un calcul transitoire Crue9 (pour carto EDD) |

Formats Crue10
--------------

Notions qui s'imbriquent :
* Étude
* Scénario
* Modèle
* Sous-modèle

Calcul Crue10
-------------

2 types de sortie :
* *.csv : traces
* *.xml (et binaires) : résultats

Ordre des services :
1. Pré-traitements réseau : optr → rptr.xml + cptr.csv
2. Pré-traitements géométriques : optg → **rptg.xml (+ rptg_0000.bin)** + cptg.csv
3. Pré-traitements conditions initiales : opti → rpti.xml + cpti.csv
4. Calcul : ocal → **rcal.xml (+ rcal_0000.bin)** + ccal.csv
