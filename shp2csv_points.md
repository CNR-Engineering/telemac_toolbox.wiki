```
usage: shp2csv_points.py [-h] [--force] [--digits DIGITS] [--sep SEP]
                         [--shift SHIFT SHIFT]
                         inname outname

@brief:
Convertir un fichier shp en un un fichier csv
X, Y, ...fields...

positional arguments:
  inname               fichier d'entrée shp (semis de points avec ou sans Z)
  outname              fichier de sortie csv (X, Y, Z, ...fields...)

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --digits DIGITS      nombre de chiffres significatifs des flottants
                       (default: 4)
  --sep SEP            séparateur de colonnes (default: ;)
  --shift SHIFT SHIFT  décalage en X et Y (en mètres) (default: None)
```
