```
usage: shp2csv_lines_add_proj.py [-h] [--force] [--digits DIGITS] [--sep SEP]
                                 [--shift SHIFT SHIFT] [--add_proj ADD_PROJ]
                                 inname outname

@brief:
Convertir un fichier shp (de type LINESTRING) en un fichier CSV
X, Y, ...fields...

/!\ Not tested on a 3D file!

positional arguments:
  inname               fichier d'entrée shp (avec des lignes)
  outname              fichier de sortie csv (X, Y, ...fields...)

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --digits DIGITS      nombre de chiffres significatifs des flottants
                       (default: 4)
  --sep SEP            séparateur de colonnes (default: ;)
  --shift SHIFT SHIFT  décalage en X et Y (en mètre) (default: None)
  --add_proj ADD_PROJ  fichier shp avec une polyligne (default: None)
```
