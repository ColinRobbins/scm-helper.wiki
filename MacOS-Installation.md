In theory it is possible to run on an Apple MAC.

**_I don’t have a Mac so have not tried it.  If you succeed, please let me know so I can update theses instructions._**

1. Install [Python 3](https://www.python.org/downloads/).

If during the Python install, you are given an option about `tk/tcl`, select the option, you’ll need it!

2. Open a terminal Windows and type
```
pip3 install scm-helper
```

3. Run the command line version.
```
scm 
```

# The GUI
The GUI is a little more tricky.   If someone can confirm the instructions below work, I can make modifications to make it easier.

You need to run Python from a terminal the type a few commands...
```
python3 
>>> from scm_helper import main
>>> main.gui()
```
The GUI should now appear.
# Without the terminal Window.
It looks like it will all run without the terminal window too.
You’ll need to follow [these](https://docs.python.org/3/using/mac.html) instructions.