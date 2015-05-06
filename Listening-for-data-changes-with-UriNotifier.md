### UriNotifier
DatabaseDao provides a method to register UriNotifier objects, which can help you listen for and respond to database changes using the standard Android ContentObserver mechanism.

UriNotifier objects are constructed with a list of Table objects that they are interested in listening to changes on:

```java
UriNotifier studentNotifier = new UriNotifier(Student.TABLE) {
    ...
}
```

A single UriNotifier can listen to as many tables as you want, or all tables (no-arg constrcutor). Or, you can create a separate UriNotifier for each table you're listening to--it's your call.

UriNotifier is an abstract class, so when you create an instance of it you will have to override the `addUrisToNotify` method it declares. This method is where your object will be notified of table writes. Using information provided by the DatabaseDao about what kind of write occurred, you can construct a Uri and add that Uri to the accumulator set also available to you in `addUrisToNotify`:

```java
UriNotifier studentNotifier = new UriNotifier(Student.TABLE) {
    public void addUrisToNotify(Set<Uri> uris, SqlTable<?> table, String databaseName,
        DBOperation operation, AbstractModel modelValues, long rowId) {
        // Notifies some constant Uri for any update on the students table
        if (Student.TABLE.equals(table)) {
            uris.add(Student.CONTENT_URI);
        }
     }
}
```

Any Uri you add to the `uris` set will get a notification once the currently running transaction has completed successfully.

Note: Uris like `Student.CONTENT_URI` will not be generated automatically, but if you declare them (or anything else) as public static final fields in your model spec classes they'll be copied to the generated model.

#### Registering UriNotifiers to DatabaseDao
This is pretty easy--just call `registerUriNotifier` on your DatabaseDao. Generally, you'll probably want to register these at DatabaseDao instantiation time, since we highly recommend that your database objects [be singletons](https://github.com/yahoo/squidb/wiki/Setting-up-a-database-for-your-app#use-your-database-instance-to-construct-a-databasedao):
```java
DatabaseDao dao = new DatabaseDao(new MyDatabase(context));
dao.registerUriNotifier(studentNotifier);
```

### Listening for changes
Generally, you'll probably want to listen for changes using an instance of SquidCursorLoader, so that your cursors will automatically be reloaded. This is pretty easy too--when constructing your SquidCursorLoader, just call `setNotificationUri`:

```java
SquidCursorLoader<Student> loader = new SquidCursorLoader(context, dao, Student.class,
    Query.select(Student.PROPERTIES));

loader.setNotificationUri(Student.CONTENT_URI);
```

Of course, you can also manually call [ContentResolver.registerContentObserver](http://developer.android.com/reference/android/content/ContentResolver.html#registerContentObserver(android.net.Uri,%20boolean,%20android.database.ContentObserver)) to register your own ContentObservers on Uris as well.

***

See also:
[Using SquidCursorLoader](https://github.com/yahoo/squidb/wiki/Using-SquidCursorLoader/)