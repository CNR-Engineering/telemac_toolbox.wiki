```
usage: slf_flux2d_solide.py [-h] [--sep SEP] [--digits DIGITS] [-f] [-v]
                            resname i2s_inname outname_short

@brief:
Calculer le débit traversant une série de section renseignée dans un fichier i2s

@warnings:
* chaque section est definie par 2 points et ne doit pas couper un contour extérieur (intersecter une pile de pont par exemple)

@info:
* le fichier i2s contient plusieurs sections (au moins une) et 2 points par ligne
* outfile : CSV with time in line and points id as column
* convention de signe: flux > 0 si l'écoulement se fait de l'amont vers l'aval entre les rives gauches et droites

positional arguments:
  resname          Serafin input filename
  i2s_inname       i2s filename (2 points per line)
  outname_short    CSV short output filename

options:
  -h, --help       show this help message and exit
  --sep SEP        CSV separator
  --digits DIGITS  significant digit for exported values
  -f, --force      force output overwrite
  -v, --verbose    increase output verbosity
```
