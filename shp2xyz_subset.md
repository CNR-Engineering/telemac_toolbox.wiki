```
usage: shp2xyz_subset.py [-h] [--force] [--digits DIGITS]
                         [--shift SHIFT SHIFT] [--include INCLUDE]
                         [--exclude EXCLUDE] [--buffer BUFFER]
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
  --include INCLUDE    fichier de polygones dont les emprises sont à conserver
                       (default: None)
  --exclude EXCLUDE    fichier de polygones dont les emprises sont à exclure
                       (exclude est prioritaire sur include) (default: None)
  --buffer BUFFER      buffer distance (>0 pour agrandir les polygones)
                       (default: None)
```
