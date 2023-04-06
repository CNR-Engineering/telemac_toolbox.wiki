```
usage: slf_int2d_v2.py [-h] [--force] [--verbose] [--var VAR [VAR ...]]
                       [-o OUTPATTERN] [--sep SEP] [--digits DIGITS]
                       resname csv_filename

@brief:
Idem slf_int2d avec quelques fonctionnalités qui diffèrent et une exécution plus rapide

@features:
Export 

positional arguments:
  resname               Serafin input filename
  csv_filename          filename with a set of points (columns: id,x,y)

options:
  -h, --help            show this help message and exit
  --force, -f           force output overwrite (default: False)
  --verbose, -v         increase output verbosity (default: False)
  --var VAR [VAR ...]   list of 2D or 3D variables (see table) (default: None)
  -o OUTPATTERN, --outpattern OUTPATTERN
                        CSV output filename pattern (without variable suffix
                        and extension) (default: None)
  --sep SEP             CSV separator (default: ,)
  --digits DIGITS       significant digit for exported values (default: 4)
```
