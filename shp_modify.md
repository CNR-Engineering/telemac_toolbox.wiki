```
usage: shp_modify.py [-h] [--attr_to_order ATTR_TO_ORDER]
                     [--shift SHIFT SHIFT] [--reverse]
                     inname outname

@brief:
Order elements (by a single field) and/or shift X,Y geometry

positional arguments:
  inname                fichier d'entree shp
  outname               fichier de sortie shp

options:
  -h, --help            show this help message and exit
  --attr_to_order ATTR_TO_ORDER
                        attribut pour trier (default: None)
  --shift SHIFT SHIFT   décalage en X et Y (en mètre) (default: None)
  --reverse             inverser l'ordre de tri (par défaut: croissant)
                        (default: False)
```
