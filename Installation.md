**Note:** piqueserver requires Python 2.7 and `virtualenv`!

## Darwin and Linux

### using pip

```
pip install piqueserver
```

### manually from git

```
git clone https://github.com/piqueserver/piqueserver
virtualenv -p python2 venv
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

**Note:** You will have to download the [Visual C++ compiler for Python 2.7](http://www.microsoft.com/en-us/download/details.aspx?id=44266)

```
virtualenv -p C:\Python27\python.exe venv
.\venv\Scripts\activate
pip install -r requirements.txt
# not working yet :(
python setup.py install

deactivate
```
