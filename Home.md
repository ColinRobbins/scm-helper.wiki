Documentation will appear here.

# Features

* Works on Windows or Linux
* Window GUI
* Backup and Restore SCM data
* Verification of member detail
* Check session and group consistency
* Check consistency of Swim England registrations with SE file
* Check [facebook](Facebook) group members are club members
* Automatic fixing of some errors
* Generation of email lists based on group/class/gender/age
* Report on DBS and Safeguarding issue
* Report on swimmers not attending
* Report on swimmers whose confirmation of details has expired
* Fully configurable (without programming skills)

# Installation
The recommended option is to use:
```pip3 install scm-helper```
To use this you will need to have installed python3.

More details for [Windows](Windows).

# Using SCM
To use the tools run
```scm```
from a Linux shell, or Windows PowerShell.
For a full list of options, see [command line options](Command Line Options).

On Windows, if no options are specified, a [GUI](gui) will be started.  Not all features are available from the GUI. 

If you installed the Windows executable, simply double click for the GUI.

## Facebook
This feature compares the members of a private Facebook group with the data in SCM.
It reports on members of the Facebook group that are not club members, or associated with club members (e.g., parent).
See [facebook](Facebook) for details of the configuration requirements.
