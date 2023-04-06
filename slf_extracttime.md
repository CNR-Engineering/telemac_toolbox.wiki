```
usage: slf_extracttime.py [-h] [--force] [--verbose] [--pos POS [POS ...]]
                          [--time TIME [TIME ...]]
                          inname outname

@brief:
exporter les enregistrements voulus

@info:
* sélection par position (0 = premier, -1 = dernier)
* sélection par temps (plus proche valeur)

positional arguments:
  inname                Serafin input filename
  outname               Serafin output filename

options:
  -h, --help            show this help message and exit
  --force, -f           force output overwrite (default: False)
  --verbose, -v         increase output verbosity (default: False)
  --pos POS [POS ...]   frame position(s) (starting at 0) (default: None)
  --time TIME [TIME ...]
                        time (in seconds) (default: None)
```
