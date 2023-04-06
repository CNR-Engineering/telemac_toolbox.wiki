```
usage: slf2shp_points.py [-h] [--verbose] [--var VAR [VAR ...]]
                         [--time TIME [TIME ...]] [--i2s_name I2S_NAME]
                         [--shift SHIFT SHIFT]
                         slf_name preffixname

@brief:
Export 2D frames as multiple shp files with a serie of variables

@features:
* select variables
* select frames by a time list (exact value are required)

positional arguments:
  slf_name              Serafin input filename
  preffixname           csv output filename

options:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --var VAR [VAR ...]   liste des variables 2D (default: None)
  --time TIME [TIME ...]
                        time (in seconds) (default: None)
  --i2s_name I2S_NAME   i2s input file (default: None)
  --shift SHIFT SHIFT   décalage en X et Y (en mètre) (default: None)
```
