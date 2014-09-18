# Schema Manager

Although OrientDB can work in schema-less mode, it also supports Schema. To know more about schema in OrientDB go [here](../orientdb.wiki/Schema.md)

![Schema](images/schema.png)

Here you can :

* Browse all the Classes of your database
* Create a new Class
* Rename/Drop a Class
* Change the [cluster selection](../orientdb.wiki/SQL-Alter-Class.html) for a Class 
* [Edit](Class.md) a class  by clicking on a class row in the table
* View all indexes created



## Create a new Class

To create a new Class just click the **New Class** button.
Some information are needed for the new class.

* Name
* SuperClass
* Alias (Optional)
* Abstract 

Here you can find more information about [Classes](../orientdb.wiki/Schema.html#class)
![newClass](images/newClass.png)

## View all indexes

When you want to have an overview of all indexes created in your database 
just click the **All indexes** button in the Schema UI and 
you will have a quick access to some information about indexes (name, type, properties..etc) and you can drop or rebuild them from here

![newClass](images/indexes.png)
