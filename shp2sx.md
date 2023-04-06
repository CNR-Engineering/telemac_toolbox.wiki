```
usage: shp2sx.py [-h] [--force] [--digits DIGITS] [--shift SHIFT SHIFT]
                 inname outname

@brief:
Convertir (et translater) un ensemble de polylignes fermées??? au format shp en sx

@features:
* choix du nombre de chiffres significatifs à écrire
* translation possible

positional arguments:
  inname               fichier d'entrée shp
  outname              fichier de sortie sx

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --digits DIGITS      nombre de chiffres significatifs des flottants
                       (default: None)
  --shift SHIFT SHIFT  décalage en X et Y (en mètre) (default: None)
```
