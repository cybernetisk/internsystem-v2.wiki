## Overview
The volunteer system uses [MySQL](https://www.mysql.com) for the database, and [Prisma.io](https://www.prisma.io/docs/getting-started) for the ORM.

<br>

### Primary Tables 
| title | in-use | description |
|--|--|--|
| User | x | Store user data |
| Semester | x | Used to filter/sort data based on semester |
| UserMembership | x | Store everyone who has paid membership to CYB |
| Session | x | Store valid browser sessions |
| ActivateToken | x | Email validation status and last validation attempt |
| Role | x | Available roles for role-based access |
| WorkLog | x | Volunteer vouchers earned | 
| VoucherLog | x | Volunteer vouchers used |
| WorkGroup |  | Used to filter/sort data based on work group |
| ShiftCafé |  | Shifts for volunteers working in the café |

<br>

### Primary tables as ER-diagram
<img src="https://github.com/user-attachments/assets/6a1ce05b-59d5-4166-b469-cb3c7e96283e" alt="main db tables" width=500/>
