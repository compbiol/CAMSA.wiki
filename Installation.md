
**CAMSA** is distributed as standalone Python package with the help of [PyPI](https://pypi.python.org/pypi) platform. Installation process is thus very simple and is supported on all major platform, where Python language interpreter is available.

 > Note: only Linux and Mac OS were tested with respect to installation. If you are considering using CAMSA on windows -- please let us know, so we can use your help in testing it out and making available for everyone else.

CAMSA supports both Python2 (2.7+) and Python3 (3.3+) out of the box. 

Simplest way to install **CAMSA** is using the command line interphase and `pip`, which comes standard with all Python interpreters. We recommend using [virtual environment](http://docs.python-guide.org/en/latest/dev/virtualenvs/) installation approach, to isolate a particular CAMSA version, so all of its site-packages do not conflict with the ones in the Python interpreter installation.

To install open your terminal and type the following commands:

    pip install virtualenv
    virtualenv camsa-env
    source camsa-env/bin/activate
    pip install camsa

This will install **CAMSA** and all the packages that it depends on. **CAMSA** installation will also provide a set of executable scripts, to work with **CAMSA** itself and the utilities, that might come in handy in pre/post data preparation/processing. All scripts are added to the Python `bin` directory. If followed the installation code above, scripts will be located in `camsa-env/bin`.

Try running **CAMSA**, as follows, to see, that all the dependencies have been resolved and installed correctly:

    camsa-env/bin/run_camsa.py --help

Upgrading to a new CAMSA version
===

To upgrade **CAMSA** to a new version simply run:

    pip install -U camsa

Make sure you current Python interpreter is the one, which was used for the installation. 

Uninstall
===
To uninstall **CAMSA** simply run 

    pip uninstall camsa

Make sure you current Python interpreter is the one, which was used for the installation. 

