```
usage: shp2csv_points_add_proj.py [-h] [--force] [--digits DIGITS] [--sep SEP]
                                  [--shift SHIFT SHIFT] [--add_proj ADD_PROJ]
                                  inname outname

@brief:
Convertir un fichier shp (de type POINT) en un fichier CSV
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
  --shift SHIFT SHIFT  décalage en X et Y (en mètre) (default: None)
  --add_proj ADD_PROJ  fichier shp avec une polyligne (default: None)
```
