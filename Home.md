# Swim Club Manager Helper
Welcome the the [Swim Club Manager](https://www.swimclubmanager.co.uk/) helper application.

# Features

* Works on Windows or Linux
* [Windows GUI](Windows-gui)
* [Backup and Restore](Backup-and-Restore) of SCM data
* Verification of member detail
* Check session and group consistency
* Check consistency of [Swim England](Swim-England) registrations with SE file
* Check [Facebook](Facebook) group members are club members
* Automatic [fixing](Fixing) of some errors
* Generation of [email lists](Email-Lists) based on group/class/gender/age
* Report on DBS and Safeguarding issue
* Report on swimmers not attending
* Report on swimmers whose confirmation of details has expired
* Fully [configurable](Configuration) (without programming skills)

# Installation
The recommended option is to use:

```pip3 install scm-helper```

To use this you will need to have installed python3.

More details for [Windows](Windows-Installation), including an option to download a self-contained `.exe` file.

If you are running linux, I'm going to assume you know about `git` and `pip3`, so you are on your own installing.

# Configuration
The tool has extensive [configuration](Configuration) options, via the file ```config.yaml``` created on first used.

# Using SCM
To use the tools run
```scm```
from a Linux shell, or Windows PowerShell.

For a full list of options, see command line [options](command-line-options).

If you installed the Windows executable, simply double click for the GUI.
### Windows
On Windows, if no options are specified, a [GUI](windows-gui) will be started.  Not all features are available from the GUI. 

## First use
On first use, a folder `scm-helper` will be created in the users home directory.   This will be populated with a default [configuration](configuration) file.

You will be prompted for the name of your swim club.  This is then stored in the `config.yaml` file.  **NOTE**, if you change this, you will not be able to access backups taken prior to the change.

### API Key
First time, you will also be asked for asked for an [API key](https://help.swimclubmanager.co.uk/portal/kb/articles/api-documentation) from Swim Club Manager, which can be found in the `Setup > Club > Club Details` menu.
### Password
You will also be asked for a password.
This password is used to encrypt the API Key (and also any backups).   This should be a unique password for this tool, and not on you use anywhere else (for example to logon to SCM).
If you forget this password see [recovery](Password-Recovery) options.  **NOTE** - if you forget the password, you will not be able to access backup files.

## Exceptions
SCM-Helper can report lots of errors.  
See the [options](Exceptions) for handling / ignoring exceptions.

# Donations.
The software was developed for free during 2020 lockdown, taking about 100 hours work.  If you find the software useful, please consider making a [donation](https://uk.virginmoneygiving.com/NottinghamLeander) to support the NHS Covid 19 appeal.

# Issues
Please report issues via the [issue](https://github.com/ColinRobbins/scm-helper/issues) page

# Author
* [Colin Robbins](https://github.com/ColinRobbins)
