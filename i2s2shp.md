```
usage: i2s2shp.py [-h] [--colname COLNAME] [--shift SHIFT SHIFT]
                  inname outname

@brief:
Convertir (et translater) un ensemble de polylignes ouvertes i2s en shp

@features:
* "value" est stocké en valeur attributaire et le nom de l'attribut est alors à renseigner
* translation possible

@warnings:
Le fichier de sortie est remplacé s'il existe déjà

@info:
L'information attributaire de "value" est stockée en tant que flottant

positional arguments:
  inname               fichier d'entree i2s (format BlueKenue)
  outname              fichier de sortie shp

options:
  -h, --help           show this help message and exit
  --colname COLNAME    column name (default: value)
  --shift SHIFT SHIFT  decalage en X et Y (en metre) (default: None)
```
