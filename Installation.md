**Note:** piqueserver requires Python 2.7 or 3.4+ (recommended)!

### using pip (all platforms)

```
pip3 install piqueserver # use `pip` or `pip2` to install for python2
```

## Darwin and Linux
### manually from git with virtualenv

TODO: add note about needing python3-dev

```
git clone https://github.com/piqueserver/piqueserver
virtualenv -p python3 venv # replace python3 with python2 if you wish to use python2
source venv/bin/activate
pip install -r requirements.txt
python setup.py install

# don't forget to deactivate the venv when finished!
deactivate
```


## Archlinux

A pkgbuild is available on the aur. Install using your favourite method.

```
pacaur -y piqueserver-git
```


## Windows Vista and later

**Note:** Python 2 is not supported on Windows and you will have to install Visual Studio Community (6GB).

NOTE: these instructions below are out of date
```
virtualenv -p C:\Python27\python.exe venv
.\venv\Scripts\activate
pip install -r requirements.txt
python setup.py install

deactivate
```
