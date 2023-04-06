```
usage: shp2xyz.py [-h] [--force] [--digits DIGITS] [--shift SHIFT SHIFT]
                  inname outname

@brief:
Convertir un fichier shp en un semis de points xyz (format BlueKenue)

@features:
* possibilité de translater les points
* formats d'entrée possibles :
** polylignes (avec Z)
** semis de points (avec Z)

positional arguments:
  inname               fichier d'entrée shp (semis de points avec ou sans Z)
  outname              fichier de sortie xyz (format BlueKenue)

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --digits DIGITS      nombre de chiffres significatifs des flottants
                       (default: None)
  --shift SHIFT SHIFT  décalage en X et Y (en mètre) (default: None)
```
