```
usage: FC_graphe-topologique.py [-h] [--out_png OUT_PNG] [--out_svg OUT_SVG]
                                [--sep SEP] [--remove_preffix]
                                fichier_drso

@brief:
Générer un schéma topologique sous forme d'image png/svg à partir d'une étude FC (fichier drso)

@warnings:
Les fichiers de sortie est écrasée si elle existe

TODO:
* les orifices ne sont pas orientés en réalité (Pb: avec le type de graph 'digraph' (DIrected graph) cela ne semble pas possible d'avoir les deux sur la double flèche)
* fusionner avec le script Crue_dc_graph.py + faire du Qt

positional arguments:
  fichier_drso       fichier d'entrée drso

options:
  -h, --help         show this help message and exit
  --out_png OUT_PNG  fichier de sortie au format png
  --out_svg OUT_SVG  fichier de sortie au format svg
  --sep SEP          ratio pour modifier l'espacement (par ex. 0.5 ou 2) [1
                     par défaut]
  --remove_preffix   suppression des préfixes des EMH ('Br_' et 'Nd_')
```
