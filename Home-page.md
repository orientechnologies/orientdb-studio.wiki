# Studio Home page

This is the new Home Page of Studio 2.0. 

![Home Page](images/login.png)

From here you can :

* Connect to an existing database
* Drop an existing database
* Create a new database
* Import a public database
* Go to the [[Server Management]]


## Connect to an existing database

To Login select a database from the databases list and use any database user. By default **reader/reader** can read records from the database, **writer/writer** can read, create, update and delete records. **admin/admin** is God.

## Drop a an existing database

Select a database from the databases list and click to the trash icon.
Studio will open a confirm popup where you have to insert

* Server User
* Server Password

and then click "Drop database" button.
You can find the server credentials in 
$ORIENTDB_HOME/config/orientdb-server-config.xml file:
```
<users>
  <user name="root" password="pwd" resources="*" />
</users>
```
## Create a new database

![Home Page](images/newDb.png)




## Import a public database

![Home Page](images/importPublic.png)