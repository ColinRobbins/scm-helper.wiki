SCM Helper can check consistency of Swim England registrations with SCM.

Export your Swim England data as a CSV file into the SCM-Helper folder in your home directory.
You will then need to do some configuration, as below.

There are two modes of operation:
* Interactive
* File based

# Interactive

To use the Interactive mode you first needs to configure [Selenium].


## Usage
### Windows GUI
Select the `Analyse Swim England Registrations Online` option for the `Reports` menu.
### Command Line
```
scm --se
```
When you select `Analyse Swim England Online` a web browser will open up, accessing Facebook.
SCM-Helper will pop up a message inviting you to access the Swim England check database.   This is protected by a Captcha - you will need to get past this manually.
Once you have the Captcha, press `Yes` on the SCM-Helper pop-up window.
SCM-Helper will now control the browser to access the data required.

# File Based

## Configuration

The CSV file must have a header row.
The mapping maps this headers to the required fields, as per the configuration.
```
files:
    "swim_england.csv":      # This must be *exact*
        check_se_number: true
        mapping:
          Firstname: 'First Name'
          Lastname: 'Surname'
          KnownAs: 'Known As'
          ASANumber: 'Member ID'
          ASACategory: 'Category'
          DOB: 'Date of Birth'
          dob_format: '%d/%m/%Y'
          ignore_group:  # Don't report errors if swimmer is in these groups
            - 'Resignations'
```
## Usage
### Windows GUI
Select the `Analyse Swim England` option for the `Reports` menu.
### Command Line
```
scm --csv swim_england.csv
```
## Other uses
The file mechanism can be used to check CSV files from other sources.
For example, we have a list from our finance secretary of full paid up members.
I use this feature to check only full paid up members are active in SCM.