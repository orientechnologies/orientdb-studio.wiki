#Security

Studio 2.0 provides a new Security Management. Here you can manage Users and Roles in a graphical way.
For a detailed description about Security in OrientDB visit [here](../orientdb.wiki/Security.md)


## Users

Here you can manage the database users:

* Search Users
* Add Users
* Delete Users
* Edit User: roles can be edited in-line, for name, status and password click the **Edit** button

![Home Page](images/users.png)

### Add Users

To add a new User click the **Add User** button, fill information about the new user
such as name, password, status, roles and then save to add the new user to the database. 

![New User](images/newUser.png)


## Roles

Here you can manage the database roles:

* Search Role
* Add Role
* Delete Role
* Edit Role

![Home Page](images/roles.png)


### Add Role

To add a new User click the **Add Role** button, fill information about the new role
such as name, parent role, mode and then save to add the new role to the database.

![New Role](images/newRole.png)

### Add Rule to a Role

To add a new security rule for the selected role just click the *Add Rule* button.
This will ask you the string of the resource that you want to secure. For a list of 
available resources visit the official documentation [here](../orientdb.wiki/Security.html#resources)

Then you can configure the permission (CRUD) to the newly created resource.


![New User](images/newRule.png)