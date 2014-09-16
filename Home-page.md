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

To create a new database click "New DB" button in the Home Page 

![Home Page](images/newDb.png)

Some information are needed to create a new database:

* Name of the database
* Type of the database (Document/Graph)
* Storage type (plocal/memory)
* Server user
* Server password 

You can find the server credentials in 
$ORIENTDB_HOME/config/orientdb-server-config.xml file:
```
<users>
  <user name="root" password="pwd" resources="*" />
</users>
```
Once created Studio will automatically login into the new database.

## Import a public database

Studio 2.0 allows you to import databases from a public repository.
These databases contains public data and bookmarked queries that and will help you to start
playing with OrientDB and OrientDB SQL. The classic bundle database 'GratefulDeadConcerts' will be moved to this public repository.

![Home Page](images/importPublic.png)

To install a public database you will need the Server Credentials
and then click to the download button of the database that you are interested
in. Then Studio will download it and install into your $ORIENTDB_HOME/databases directory.
Once finished Studio will automatically login into the new installed database.