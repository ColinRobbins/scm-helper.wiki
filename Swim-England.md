TODO

## Configuration

File must have a header row.
The mapping maps this headers to the required fields.

```
files:
    "swim_england.csv":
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