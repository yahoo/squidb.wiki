### Required setup
Users of SquiDB create a subclass of AbstractDatabase to manage database administration. AbstractDatabase handles all the business logic of opening/closing the database and triggering migrations when the db version has changed and needs to be upgraded. Your custom subclass of it only needs to implement a few abstract methods to be up and running.

Required methods:
```java
String getName(); // The name to use for the database file.

int getVersion(); // The current database version.
                  // If this value is incremented between database opens, a migration will be triggered

Table[] getTables(); // Return the tables that should be created when initializing a new database

void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion); // Handle database upgrades
```

We recommend that unless you have multiple database files in your app that you implement your AbstractDatabase subclass as a singleton.

Most of the time, you will not use your database class for reading and writing to the database. Instead, construct an instance of DatabaseDao, passing an instance of your database class in the DatabaseDao constructor, and use DatabaseDao for reading and writing data.

### Optional setup

There are several optional methods you can override as well. Here are some common ones:
```java
View[] getViews(); // Like getTables(), but for SQL views. Return the Views that should be created.

Index[] getIndexes(); // Return any Indexes that should be created when initializing a new database.

void onTablesCreated(SQLiteDatabase db); // Called after tables (and other database members)
                                         // have been created when initializing a new database

void onError(String message, Throwable error); // The default implementation logs errors
```

For a complete list of protected methods your AbstractDatabase subclass can override, see the [AbstractDatabase](https://github.com/yahoo/squidb/blob/master/squidb/src/com/yahoo/squidb/data/AbstractDatabase.java) javadocs.

### Use your database instance to construct a DatabaseDao
DatabaseDao is the preferred object for all database reads and writes, and is constructed as a wrapper to an AbstractDatabase subclass:

```java
DatabaseDao dao = new DatabaseDao(new MyDatabase(context));
```

It is *highly* recommended that you create your AbstractDatabase subclass and its corresponding DatabaseDao as singletons--this will save you a ton of hassle trying to debug concurrent DB access. Just make them singletons and you won't have to worry about it.

***
See also:
* [Defining table schemas](https://github.com/yahoo/squidb/wiki/Defining-table-schemas)
* [Implementing database upgrades](https://github.com/yahoo/squidb/wiki/Implementing-database-upgrades)
* [Using DatabaseDao](https://github.com/yahoo/squidb/wiki/Using-DatabaseDao)