```
usage: slf_anal.py [-h] [--force] [--verbose]
                   [--var2del VAR2DEL [VAR2DEL ...]]
                   [--var2keep VAR2KEEP [VAR2KEEP ...]] [--ech ECH]
                   [--start START] [--end END] [--shift SHIFT SHIFT]
                   inname outname

@brief:
Extraire une partie d'un slf

@features:
* échantionnage et intervalle temporels
* suppression de variables en précisant soit les variables à conserver, soit les variables à supprimer (le choix est exclusif)
* _ajout de variables suivantes (EN COURS DE REALISATION)_
** S = B+H
** H = S-B
** M = sqrt(U²+V²)
** US = f(W,H,M)
** TAU = rho*US²

positional arguments:
  inname                Serafin input filename
  outname               Serafin output filename

options:
  -h, --help            show this help message and exit
  --force, -f           force output overwrite (default: False)
  --verbose, -v         increase output verbosity (default: False)
  --var2del VAR2DEL [VAR2DEL ...]
                        variable(s) to delete (default: [])
  --var2keep VAR2KEEP [VAR2KEEP ...]
                        variable(s) to keep (default: [])
  --ech ECH             frequency sampling of inname (default: 1)
  --start START         minimum time (default: -inf)
  --end END             maximum time (default: inf)
  --shift SHIFT SHIFT   translation (x_distance, y_distance) (default: None)
```
