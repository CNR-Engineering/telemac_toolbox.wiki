```
usage: xyz2shp.py [-h] [--shift SHIFT SHIFT] [--append APPEND [APPEND ...]]
                  inname outname

@brief:
Convertir (et translater) un semis de points au format xyz en shp

positional arguments:
  inname                fichier d'entree xyz (format BlueKenue)
  outname               fichier de sortie shp

options:
  -h, --help            show this help message and exit
  --shift SHIFT SHIFT   decalage en X et Y (en metre) (default: None)
  --append APPEND [APPEND ...]
                        liste des fichiers (du même type que inname) à ajouter
                        (default: [])
```
