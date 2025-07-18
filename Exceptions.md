Some issues you detect will be temporary.  To prevent the tools from repeating them add one of the following to the Notes field in the user entry in SCM:
* API: Coach no DBS OK
* API: Coach no Safeguard OK
* API: Coach no sessions
* API: Coach permission OK
* API: no email OK
* API: different email OK
* API: non swimming master
* API: no sessions OK
* API: two groups OK
* API: no groups OK
* API: Allow records

To make this temporary, append a date. e.g., 
```
API: no email OK (01/07/2020)
```
Reporting will restart after the given date.

For a general exception, preventing all issues for an error add (with an optional date):
```
API: Exception
```

## Configuration
You can also ignore issues via the [configuration](Configuring-Reporting-of-Issues) file.