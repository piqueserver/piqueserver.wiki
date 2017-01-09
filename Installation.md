**Note:** piqueserver requires Python 2.7 and `virtualenv`!

## Darwin and Linux
1. `virtualenv -p python2 venv && venv/bin/pip install -r requirements.txt`
2. `. venv/bin/activate`
3. `python setup.py install`
4. `deactivate` (when finished)

## Windows Vista and later
**Note:** You will have to download the [Visual C++ compiler for Python 2.7](http://www.microsoft.com/en-us/download/details.aspx?id=44266)

1. `virtualenv -p C:\Python27\python.exe venv`
2. `.\venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. `python setup.py install` (not working yet)
5. `deactivate` (when finished)