```
usage: generate_modified_copies.py [-h] [--force] [--verbose]
                                   [--out_folder OUT_FOLDER] [--sep SEP]
                                   [--encoding ENCODING]
                                   inname filecsv

@brief:
Script de génération de copies de fichier(s) en lisant les modifications dans un fichier CSV

@info:
Le fichier CSV doit respecter les conventions suivantes :

* la première ligne correspond à l'entête du CSV et reprend tous les mots-clés à chercher
* ensuite une ligne par fichier de sortie avec dans chaque cellule la valeur à remplacer

positional arguments:
  inname                fichier d'origine
  filecsv               fichier CSV des valeurs à attribuer

options:
  -h, --help            show this help message and exit
  --force, -f           force output overwrite (default: False)
  --verbose, -v         increase output verbosity (default: False)
  --out_folder OUT_FOLDER
                        dossier de sortie (default: None)
  --sep SEP             séparateur de colonnes (default: ,)
  --encoding ENCODING   encodage du fichier inname et des fichiers de sortie
                        (default: utf-8)
```
