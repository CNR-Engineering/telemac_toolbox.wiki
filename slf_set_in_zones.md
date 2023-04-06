```
usage: slf_set_in_zones.py [-h] [--force] [--verbose] [--var VAR [VAR ...]]
                           inname outname i2s_name

@brief:
Modifier les variables d'un résultat 2D dans les zones définies par des polylignes

@info:
Toutes les variables sont modifiées
Les polygones peuvent se chevaucher mais le dernier polylgone lu écrasera les valeurs précédentes

@prerequisites:
* La valeur des polygones est utilisée comme valeur de remplacement

positional arguments:
  inname               Serafin input filename
  outname              Serafin output filename
  i2s_name             BlueKenue 2D polyline file (i2s format)

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --verbose, -v        increase output verbosity (default: False)
  --var VAR [VAR ...]  liste des variables 2D (default: None)
```
