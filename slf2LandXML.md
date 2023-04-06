```
usage: slf2LandXML.py [-h] [--force] [--verbose] [--var VAR]
                      [--shift SHIFT SHIFT] [--digits DIGITS] [--pos POS]
                      resname xmlname

Convertir un résultat Telemac en fichier LandXML
Le maillage 2D est écrit avec une valeur par noeud, en choissisant :
* le numéro de l'enregistrement (par défaut le dernier: -1)
* la variable à extraire (ex: S ou M)

Format LandXML:
- <Pnts> avec les coordonnées (X, Y, Z)
- <Faces> contenant le tableau de connectivité (ikle2d)

positional arguments:
  resname              Fichier Serafin d'entrée
  xmlname              Fichier LandXML de sortie

options:
  -h, --help           show this help message and exit
  --force, -f          force output overwrite (default: False)
  --verbose, -v        increase output verbosity (default: False)
  --var VAR            variable 2D du résultat Telemac (default: None)
  --shift SHIFT SHIFT  decalage en X et Y (en metre) (default: None)
  --digits DIGITS      nombre de chiffres après la virgule (default: 4)
  --pos POS            position de l'enregistrement temporel (commence à 0,
                       valeur négative possible) (default: -1)
```
