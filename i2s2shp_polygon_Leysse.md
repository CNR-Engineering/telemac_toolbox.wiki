```
usage: i2s2shp_polygon_Leysse.py [-h] [--colname COLNAME]
                                 [--shift SHIFT SHIFT]
                                 [--append APPEND [APPEND ...]]
                                 inname outname

@brief:
Convertir (et translater) un ensemble de polylignes fermées i2s en shp

@features:
* "value" est stocké en valeur attributaire et le nom de l'attribut est alors à renseigner
* translation possible

@warnings:
Le fichier de sortie est remplacé s'il existe déjà

@info:
L'information attributaire de "value" est stockée en tant que flottant

positional arguments:
  inname                fichier d'entree i2s (format BlueKenue)
  outname               fichier de sortie shp

options:
  -h, --help            show this help message and exit
  --colname COLNAME     column name (default: value)
  --shift SHIFT SHIFT   decalage en X et Y (en metre) (default: None)
  --append APPEND [APPEND ...]
                        liste des fichiers (du même type que inname) à ajouter
                        (default: [])
```
