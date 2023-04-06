```
usage: slf_check_hardlines.py [-h] [--force] [--verbose] [--dist DIST]
                              resname i2s_name

@brief:
Vérifier que les points sont assez proches des noeuds du maillage (permet de vérifier les maillages issus de BlueKenue)

@features:
* les points de la ligne dure (hardline) sont parcourus et si aucun noeud du maillage se situe à proximité (distance seuil à définir), le noeud le plus proche est affiché (c'est vers ce noeud que se situe le problème, la ligne dure n'a pas été respectée)
* la distance seuil est paramétrable avec l'option `--dist`

positional arguments:
  resname        Serafin input filename
  i2s_name       i2s input filename

options:
  -h, --help     show this help message and exit
  --force, -f    force output overwrite (default: False)
  --verbose, -v  increase output verbosity (default: False)
  --dist DIST    distance minimale (default: 0.01)
```
