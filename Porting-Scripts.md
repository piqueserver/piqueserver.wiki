Piqueserver still supports scripting just as PySnip did!
However, since Piqueserver has had much refactoring and improvements since forking from PySnip, some scripts that work with PySnip, may not work immediately with Piqueserver.
Never fear! The piqueserver team has avoided breaking changes regarding scripts as much as possible, and here are some details on some points that could be breaking changes.


## Importing feature_server modules

Piqueserver is now installed for running with `pip` or `python setup.py install`, and now the preferred method of importing its modules from scripts needs to include the `piqueserver` package name. For example:

```
from piqueserver.commands import name, add
import piqueserver.map
from piqueserver import cfg
```

Note that for now, for more backwards compatibility and to help get current scripts working quicker, the old method of importing modules directly (like `from commands import name` or `import map`) will still work, but is deprecated and likely to be removed in future releases.


## map.DEFAULT_LOAD_DIR and other constants

This constant in `feature_server/map.py` is no longer, along with potentially others.
Now, if you wish to get the map directory, you can use something like:

```
import os
from piqueserver import cfg
map_dir = os.path.join(cfg.config_dir, 'maps')
```

Many previously global constants have now been moved to `feature_server/cfg.py` for global access to the `cfg` module containing current settings.
For example, you can access the entire `config.json` dictionary object with `cfg.config`.
Future work on Piqueserver will include documenting useful values stored in `cfg` to help with script writing.

## Feedback and Support

If you have any feedback, comments, feature suggestions, or would like any help with scripts and piqueserver, please feel free to open a new issue on Github! 😄 