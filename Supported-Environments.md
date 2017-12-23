Piqueserver currently supports the following Versions of CPython: 2.7, 3.4, 3.5, and 3.6

Python2 Support is going to be dropped soon so new features of the language can be used. Currently, it is planned to support Python2 for two more releases after the first release with Python3 support, `0.1.1`.

### Migration

To Migrate an existing installations over, follow the following steps:

 1. Make sure Python3.4+ is installed on your system, for example with `python3 --version`
 2. Make sure the Python3 version of pip is installed on your system, for example with `pip3 --version`
 3. `pip uninstall piqueserver`
 4. `pip3 install --upgrade piqueserver`
 5. Start up your server again and verify no errors are shown in the console

### Possible issues with a python2 -> python3 migration

Python3 has changed many internals of the python language. Because of that, some subtle bugs might occur.

Old pyspades scripts will likely be broken by this change too. If this happens, just open an issue or chat with us and we will work with you to get it ported to the new version!