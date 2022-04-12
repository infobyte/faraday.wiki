# Users **(V3 Deprecated)**
---
During the Faraday Server setup process an administrator user is created. Default username is _faraday_ and the password will be created randomly. Store this password to be able to change it later on if needed. 

!!! info
    If you wish to change your password, run faraday-manage change-password. 

To manage users start a session in the Web UI and then click on the Faraday slider menu on the right of the screen and then on Users : 

![](images/users/menu.png)

A list containing all the users will show up, including buttons to create, edit or delete.
## Roles

Faraday supports four types of Roles with different levels of access to the application.

* Admin: This role lets the administrator manipulate options regarding users, workspaces, vulnerabilities, reports, etc.

* Pentester: This role is allowed to access permitted workspaces and create, edit or erase vulnerabilities.

* Asset Owner: This role is similar to the Client role, but can modify Vulnerabilities' Status and add Comments, so it's useful for people working in remediation. 

* Client: This role is allowed to access permitted workspaces without being able to modify anything.

![](images/users/users.gif)

## Advanced user management
You have further options for user management available by using the  faraday-manage  command inside your Faraday Server instance. With said command, you can

* change-password: Changes the password of a user.

* create-superuser: Create ADMIN user for your Faraday instance.

* rename-user: Change username of a user.
## LDAP/AD Integration

You can also enhance your User management inside Faraday with our LDAP/Active Directory integration. More information available [here](LDAP.md). 