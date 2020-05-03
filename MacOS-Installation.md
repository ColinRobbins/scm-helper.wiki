You will need Python 3.  By default a Mac has Python 2, it will not work with Python 2.

Install [Python 3](https://www.python.org/downloads/).

If during the Python install, you are given an option about `tk/tcl`, select the option, you’ll need it!

# Install SCM Helper
## Install via pip3
Open a terminal Windows and type
```
pip3 install scm-helper
```

Run the command line version.
```
scm 
```
## Install via Git
Open a terminal Windows and type
```
git clone https://github.com/ColinRobbins/scm-helper.git
cd scm-helper/
python3 setup.py install
```
Then to run
```
scm 
```
or
```
python3 scm.py
```
# Updating
Either
```
pip3 install scm-helper --upgrade
```
or
```
git pull
```
depending on how you installed it.
# Running without the terminal Window.
It looks like it will all run without the terminal window too.
You’ll need to follow [these](https://docs.python.org/3/using/mac.html) instructions.