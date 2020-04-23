
# Executable
A self contained executable can be [Downloaded](https://github.com/ColinRobbins/scm-helper/raw/master/download/scm.zip)
Simply download the `zip` file, unpack the `scm.exe` file. 
## Run
Double click `scm.exe`. For help using the interface see [Windows](Windows).

To use the command line version use `scm-cmd.exe` (useful for scheduling daily updates of lists).

# Source
Many will be rightly concerned about downloading an executable from an Internet source.
Your alternative is to download the python source...

To use the source distribution first download and install [Python](https://www.python.org/downloads/windows/).  

Then the recommended option is to use:

```
pip3 install scm-helper
```

As an alternative you can also clone this repo.  If cloning, be sure to clone the **master** branch.
## Run
```
py setup.py install
scm
```


# Updates
To get the latest software, depending on how you got the software use either:
* download the latest `scm.zip`, or
* `git pull` and re-run `py setup.py install`, or
* `pip3 install scm-helper --upgrade`
