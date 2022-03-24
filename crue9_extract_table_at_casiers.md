```
usage: crue9_extract_table_at_casiers.py [-v] ers_path csv_path

________________________________________________________________________________

Extraire un tableau pour un Run en transitoire avec comme colonne :
- emh: nom de l'EMH
- Q: débit maximum (m3/s)
- Z: niveau maximum (mNGF)
- surf(m2): surface planimétrique (m²)
- vol.(mm3): volume (Mm³)
- hmoy : hauteur moyenne maximum, calculée comme ratio Vol/Splan (m)

Pour avoir un fichier ERS exploitable, il faut appeler IMPRES avec la carte `EXCEL` et une série de cartes `CASIER`
dans le fichier DRS.
________________________________________________________________________________

~> Arguments positionnels obligatoires:
  ers_path       chemin vers le fichier ERS à lire (fichier .ERS)
  csv_path       chemin vers le fichier CSV de sortie

~> Arguments optionnels:
  -v, --verbose  rendre le script plus verbeux (mode debug) (default: False)
```

