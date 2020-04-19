SCM Helper can check consistency of Swim England registrations with SCM.  

Export your Swim England data as a CSV file into the SCM-Helper folder in your home directory.
You will then need to do some configuration, as below.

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
# Usage
## Windows GUI
Select the `Analyse Swim England` option for the `Reports` menu.
## Command Line
```
scm --csv swim_england.csv
```
# Other uses
This mechanism can be used to check CSV files from other sources.
For example, we have a list from our finance secretary of full paid up members.
I use this feature to check only full paid up members are active in SCM.