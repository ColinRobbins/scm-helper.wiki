You can configure the issues that are reported by SCM Helper, by changing the message printed or stopping the issue being reported.
## Configuration
```
issues:
    E_CONFIRMATION_EXPIRED:
        ignore_error: true
        message: "Confirmation expired"
```
Where
* `ignore_error`

    Is `true` or `false`. 
    Default is `false`.
* `message`

    A replacement error message to print 

## Full list of issue codes.

* **E_ABSENT** 

    Absent
* **E_ASA** 

    No Swim England number
* **E_COACH_WITH_SESSIONS** 

    Coach with swim sessions in profile
* **E_COACH_ROLE** 

    In coach role, but not a coach
* **E_CONFIRM_DIFF** 

    Difference in confirmation dates
* **E_CONFIRMATION_EXPIRED** 

    Confirmation expired
* **E_DATE** 

    Error in date format
* **E_DATE_JOINED** 

    No date joined
* **E_DBS_EXPIRED** 

    DBS Expiring/Expired
* **E_DOB** 

    No date of birth
* **E_DUPLICATE** 

    Duplicate user
* **E_EMAIL_MATCH** 

    Swimmers email does not match parents
* **E_EMAIL_SPACE** 

    Space in email
* **E_GENDER** 

    No Gender
* **E_INACTIVE** 

    Inactive
* **E_INACTIVE_TOOLONG** 

    Inactive for too long
* **E_LIST_ERROR** 

    Error in email list
* **E_LOGIN_TOO_YOUNG** 

    Swimmer with login: too young
* **E_JOB** 

    Job description but not a volunteer
* **E_NAME_CAPITAL** 

    Check name capitilisation
* **E_NEVERSEEN** 

    Never seen
* **E_NEVER_ATTENDED** 

    Never attended
* **E_NO_CHILD** 

    Parent, no children
* **E_NO_COACH** 

    No coach
* **E_NO_CONDUCT** 

    Code of Conduct missing
* **E_NO_CONDUCT_DATE** 

    Code of Conduct not signed
* **E_NO_DBS** 

    No DBS
* **E_NO_EMAIL** 

    No email address
* **E_NO_GROUP** 

    Swimmer with no group
* **E_NO_JOB** 

    No job description
* **E_NO_LEAVE_DATE** 

    Inactive member with no leaving date
* **E_NO_LOGIN** 

    No login
* **E_NO_PARENT** 

    Swimmer with no parent
* **E_NO_REGISTER** 

    Register not taken
* **E_NO_RESTRICTIONS** 

    In role with no restrictions
* **E_NO_ROLE_COACH** 

    Coach not in a coach role
* **E_NO_SAFEGUARD** 

    No Safeguarding
* **E_NO_SESSIONS** 

    Coach with no sessions
* **E_NO_SWIMMERS** 

    No swimmers
* **E_NOT_A_COACH** 

    Not a coach, but in coach role
* **E_NOT_ATTENDED** 

    Swimmer not attended a session for given period of time
* **E_NOT_CONFIRMED** 

    Not confirmed
* **E_NOT_IN_SESSION** 

    Member not is any sessions for the group
* **E_NOT_IN_GROUP** 

    Member not in group required for the session
* **E_TYPE_GROUP** 

    Member not in group required for the type
* **E_NUM_PARENTS** 

    More than two parents
* **E_OWNPARENT** 

    Swimmer is own parent
* **E_PARENT_AGE** 

    Parent too young
* **E_PARENT_AGE_TOO_OLD** 

    Child too old to have parent
* **E_PERMISSION_EXTRA** 

    Extra session permission
* **E_PERMISSION_MISSING** 

    Missing permission
* **E_SAFEGUARD_EXPIRED** 

    Safeguarding Expiring/Expired
* **E_SESSIONS** 

    Members has session, but in no sessions group
* **E_TOO_OLD** 

    Too old for group
* **E_TOO_YOUNG** 

    Too young for group
* **E_TWO_GROUPS** 

    Swimmers in two groups
* **E_TYPE** 

    swimmer has wrong type for group
* **E_TYPE_GROUP** 

    Member not in group required for the type
* **E_UNKNOWN** 

    Not a swimmers/parent/coach/official.  Who are they
* **E_UNUSED_LOGIN** 

    Login not used
* **E_VOLUNTEER** 

    Not marked as a volunteer

