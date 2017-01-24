## view of help output

```
$ piqueserver --help                                                                                                                                                                                      master 
usage: piqueserver [-h] [-c CONFIG_FILE] [-j JSON_PARAMETERS] [-d CONFIG_DIR]
                   [--copy-config]

piqueserver is an open-source Python server implementation for the voxel-based
game "Ace of Spades".

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG_FILE, --config-file CONFIG_FILE
                        specify alternate config file (relative to config dir
                        if relative path)
  -j JSON_PARAMETERS, --json-parameters JSON_PARAMETERS
                        add extra json parameters, overwriting that in config
                        file
  -d CONFIG_DIR, --config-dir CONFIG_DIR
                        the directory which contains maps, scripts, etc (in
                        correctly named subdirs) - default is
                        ~/.config/piqueserver
  --copy-config         copies the default/example config to the default
                        location or as specified by "-d"
```

## explanation

### `-h` or `--help`

self explanatory - display help about running

### `-c` or `--config-file`

Takes a parameter which is the path to the desired configuration file. Defaults to `config.json` is the configuration directory.