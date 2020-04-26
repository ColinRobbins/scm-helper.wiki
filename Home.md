# Swim Club Manager Helper
Welcome the the [Swim Club Manager](https://www.swimclubmanager.co.uk/) helper application.
# Installation

See the instructions for installation on [Windows](Windows-Installation), [linux](Linux-Installation) and [Apple Mac](MacOS-Installation).

# Configuration
The tool has extensive [configuration](Configuration) options, via the file ```config.yaml``` created on first used.

# Using SCM Helper
If you [installed the Windows executable](windows-installation), simply double click for the [Windows GUI](Windows).

To use the command line tools run
```scm```
from a Linux shell, or Windows PowerShell.

For a full list of options, see command line [options](command-line-options).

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
The software was developed for free during 2020 lockdown, taking over 100 hours work.  If you find the software useful, please consider making a [donation](https://uk.virginmoneygiving.com/ColinRobbins) to support the NHS Covid 19 appeal.

# Issues
Please report issues via the [issue](https://github.com/ColinRobbins/scm-helper/issues) page

# Author
* [Colin Robbins](https://github.com/ColinRobbins)

# Contributions
See [contributing](https://github.com/ColinRobbins/scm-helper/blob/master/CONTRIBUTING.md).
