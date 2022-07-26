Les scripts en ligne de commande (dossier `cli` des sources) sont documentés dans ce wiki.

Utilisez le bandeau latéral pour voir l'aide de l'outil souhaité.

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
