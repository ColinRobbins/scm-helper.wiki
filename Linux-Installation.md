The recommended option is to use:

```
pip3 install scm-helper
```

To use this you will need to have installed python3.

As an alternative you can also clone this repo, then run
```
python3 setup.py
```
Annoyingly, you might also need the Python `tk-inter` package, even though it's not used on Linux.  Can't quite figure the dependencies to stop it!
Installation is simple...
```
sudo apt-get install python-tk
```
# Running
Simply type `scm` in a shell.

# Updates
To get the latest software use either:
* `pip3 install scm-helper --upgrade`
or
* `git pull` and re-run `py setup.py`