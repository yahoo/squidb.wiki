ContentProviders are tricky. Unfortunately SquiDB can't generate a ContentProvider for you like it can generate model classes. The amount of variation and flexibility with what you can do inside a ContentProvider--and the amount of care that must be taken when you expose your data to the outside world--makes such automations extremely difficult. We have some ideas in mind to make it easier, but nothing ready to be announced.

The good news is SquiDB includes a handful of features that integrate well with standard patterns used to implement ContentProviders and takes into account a variety of complications when you have a public facing API for your private data. We'll introduce the tools first, and then we'll build a hypothetical ContentProvider that leverages them.

## Tools

### ViewModels and "Subquery Models"

ViewModels are SquiDB models whose properties reference those of other models and whose data is represented by a View in the database. A more thorough explanation of ViewModels is found on the page [Model specs for SQL views](https://github.com/yahoo/squidb/wiki/Model-specs-for-SQL-views).

"Subquery Models" are exactly the same as ViewModels, except instead of generating a View, SquiDB generates a SqlTable called `SUBQUERY` from the @ViewQuery annotated Query object. You can create a "Subquery Model" by adding `isSubquery="true"` to the @ViewModelSpec definition. Just like ViewModels, "Subquery Models" can be mapped back to their constituent models.

### ProjectionMap

ProjectionMap <link> is a simple mapping from Strings to Fields. It serves several purposes: validating column names passed in a projection, converting projection elements into Fields for a Query, and providing a default projection when a null or empty projection is provided by the caller. It is used together with ContentProviderQueryBuilder.

### ContentProviderQueryBuilder

ContentProviderQueryBuilder is a lightweight helper class that is responsible for taking raw arguments passed to your provider's `.query()` method and transforming them into SquiDB objects so you can use them in a Query. You provide it a ProjectionMap, a data source (like a Table), and a suitable default ordering in advance (if applicable), then use it to construct Query objects incorporating the caller's arguments.

ContentProviderQueryBuilder can operate with "strict mode" turned on or off. For reasons that will be explained under [Protecting against Injection](https://github.com/yahoo/squidb/wiki/Protecting-against-SQL-Injection), you should always provide a ProjectionMap and you should always enable strict mode when handling arguments from a third party caller.

## Building a ContentProvider

### Motivations

Let's make a few assumptions:

1. We have some number of model classes generated from ModelSpec files.
2. We have a subclass of AbstractDatabase
3. We have data that we want to share with other apps

Point #3 might not apply to your app, but it motivates use of the tools described above and the patterns that will be introduced later.

ContentProvider operations are addressed using URIs. In other solutions that try to automate a ContentProvider, often tables and rows are mapped to URIs of the form `content://authority/table` and `content://authority/table/id`, respectively. While it seems natural to do so, this approach has some drawbacks:

* How do you execute a query with joins or compound selects in such a model? Where do you inject such logic into those providers? How do you automate URIs for that?
* When you document your provider's URIs as an API for third parties, you are necessarily revealing your schema to the world. ContentProviders are not just a means for exposing your data; they are just as much a means for _hiding_ your data.
* If your published API is strictly tied to your schema and your schema changes, you will adversely affect clients that have compiled against prior versions of your API. You are forced to decide between maintaining the same schema, or breaking compatibility with existing third parties.

We Brethren of the Tentacle believe this is not the best approach. Instead, we advise that a content URI should correspond to a particular "perspective" or subset of the data; it need not be from a particular table, nor a single table, nor any table at all. There need not be a URI per table nor a table per URI.

### Defining a Contract

A common practice is to publish a ContentProvider API as a "contract" class, similar to [ContactsContract](https://developer.android.com/reference/android/provider/ContactsContract.html) or [CalendarContract](https://developer.android.com/reference/android/provider/CalendarContract.html). We recommend looking at your contract as if you were a third party, defining the URIs that make the most sense as a consumer of your ContentProvider's data, and then using SquiDB to bridge the gap between your schema and your contract.

Let's create a hypothetical schema and a hypothetical API, and see how we can build a ContentProvider to support our creation. Here are some tables that model (in a _**very**_ sophisticated way) a university:

```
TABLE students
    _id, name, enroll_date
TABLE faculty
    _id, name, department, social_security_number
TABLE courses
    _id, code, start_date, end_date, credits, instructor
TABLE course_completions
    _id, student_id, course_id, grade
```

ModelSpec files for each of these can be seen here: [Model Specs](https://gist.github.com/jdkoren/8af69670cee8c88e28e9)

Here are the types of URIs a consumer might expect to be able to query (sans the content://authority):
<table>
  <tr>
    <td><b>Students</b></td>
    <td><b>Faculty</b></td>
    <td><b>Courses</b></td>
  </tr>
  <tr>
    <td>/students</td>
    <td>/faculty</td>
    <td>/courses</td>
  </tr>
  <tr>
    <td>/students/#</td>
    <td>/faculty/#</td>
    <td>/courses/#</td>
  </tr>
  <tr>
    <td>/students/#/courses</td>
    <td>/faculty/#/courses</td>
    <td>/courses/#/faculty</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>/courses/#/students</td>
  </tr>
</table>

We have four tables, but there is no sense exposing the `course_completions` table directly as it mainly serves to map a student's participation in various courses over time, so our API only contains 3 entities with top-level paths. Now let's consider the data (or columns) pertaining to each entity that a consumer might expect us to provide:
```
Students { _id, name, enroll_date, credits_earned, gpa }
Faculty { _id, name, department }
Courses { _id, code, start_date, end_date, credits, instructor, in_progress }
```

Notice that for Students and Courses there are some additional columns not defined in the schema (`credits_earned`, `gpa`, and `in_progress`), but these are data that would be sensible to provide to a consumer. Additionally, Faculty does not return some data that should remain private (`social_security_number`). As mentioned before, we want to treat URIs as "perspectives" of the data; to create suitable perspectives, we need to hide some columns from one entity and fabricate new columns in other entities. The tools described earlier will help us reconcile these disparities.

We can build a contract now that looks like this: [UniversityContract]
(https://gist.github.com/jdkoren/29308a5bb10583e27ad3)

### Query

#### Using ProjectionMap with ContentProviderQueryBuilder

Let's address the private column (`social_security_number`) in the faculty table. The contract itself already hides the existence of this column, so now we just need to prevent the caller from including the column name in the supplied projection. We must also consider the case where the caller's projection is null or empty, signifying that all columns should be returned. In other words, we never want either of these to occur:

```sql
SELECT social_security_number FROM faculty ...
SELECT * FROM faculty ...
```

Using ContentProviderQueryBuilder and providing a ProjectionMap guards against both of these scenarios. First we'll make a ProjectionMap:

```java
public class UniversityProvider extends ContentProvider {
    ...

    private static final ProjectionMap FACULTY_PROJECTION_MAP = new ProjectionMap();
    static {
        FACULTY_PROJECTION_MAP.put(BaseColumns._ID, FacultyMember.ID);
        FACULTY_PROJECTION_MAP.put(Faculty.NAME, FacultyMember.NAME);
        FACULTY_PROJECTION_MAP.put(Faculty.DEPARTMENT, FacultyMember.DEPARTMENT);
    }
}
```

Here we've used the two-argument `.put(String, Property)` method. Alternatively, if the Property already has the proper alias, you can just add it with `.put(Property)` method, which will map it to its current name.

Now that we have the ProjectionMap, we'll start our implementation of `.query()` and the relevant members that are needed.

```java
public class UniversityProvider extends ContentProvider {
    ...

    private DatabaseDao databaseDao;

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        Query query = null;
        switch (URI_MATCHER.match(uri)) {
        case FACULTY: // content://authority/faculty
            query = buildFacultyQuery(projection, selection, selectionArgs, sortOrder);
            break;

        default:
            throw new UnsupportedOperationException("Unknown uri: " + uri);
        }

        SquidCursor<?> cursor = databaseDao.query(null, query);
        return cursor;
    }

    private Query buildFacultyQuery(String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        ContentProviderQueryBuilder builder = new ContentProviderQueryBuilder()
                .setStrict(true)
                .setProjectionMap(FACULTY_PROJECTION_MAP)
                .setDataSource(FacultyMember.TABLE)
                .setDefaultOrder(FacultyMember.NAME.asc();
        return builder.build(projection, selection, selectionArgs, sortOrder);
    }
}
```

The call to `.build()` will evaluate the caller's projection against the ProjectionMap. Items that are not found in the ProjectionMap will either be omitted or will throw an exception, depending on whether you have enabled strict mode in the ContentProviderQueryBuilder. This ensures no column names other than the ones you allow are ever used in a query. If the caller provides a null or empty projection, a default projection will be created with the Fields in the ProjectionMap, so your query always selects explicit columns and never selects `*`.

Querying a faculty member by ID is the same with the addition of an extra WHERE criterion:

```java
case FACULTY_ID: // content://authority/faculty/#
    query = buildFacultyQuery(projection, selection, selectionArgs, sortOrder);
    query.where(FacultyMember.ID.eq(ContentUris.parseId(uri));
    break;
```

#### Using a "Subquery Model"

Now let's address the Courses entity, for which we want to add a column to be returned that indicates whether this is a Course still in progress. One way to accomplish this is by using a "Subquery Model" like the following: [ContractCourse spec](https://gist.github.com/jdkoren/c9eca9a60aee2515164b)

The `IN_PROGRESS` property is the only one that does not reference an existing Property in another model; instead it is a BooleanProperty built from a Function. Let's add the projection map as well as some new cases to the switch in `.query()`:  

```java
public class UniversityProvider extends ContentProvider {
    ...

    private static final ProjectionMap COURSES_PROJECTION_MAP = new ProjectionMap();
    static {
        COURSES_PROJECTION_MAP.putAll(ContractCourse.PROPERTIES);
    }

    private DatabaseDao databaseDao;

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        Query query = null;
        switch (URI_MATCHER.match(uri)) {
        	...
    	case COURSES: // content://authority/courses
    		query = buildCoursesQuery(projection, selection, selectionArgs, sortOrder);
            break;
        case COURSES_ID: // content://authority/courses/#
    		query = buildCoursesQuery(projection, selection, selectionArgs, sortOrder);
    		query.where(ContractCourse.ID.eq(ContentUris.parseId(uri));
            break;
        default:
            throw new UnsupportedOperationException("Unknown uri: " + uri);
        }

        SquidCursor<?> cursor = databaseDao.query(null, query);
        return cursor;
    }

    ...

    private Query buildCoursesQuery(String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        ContentProviderQueryBuilder builder = new ContentProviderQueryBuilder()
                .setStrict(true)
                .setProjectionMap(COURSES_PROJECTION_MAP)
                .setDataSource(ContractCourse.SUBQUERY);
        return builder.build(projection, selection, selectionArgs, sortOrder);
    }
}
```

This should look extremely similar to how we handled Faculty URIs. We still use the ProjectionMap, and now we specify `ContractCourse.SUBQUERY` as the table to select from. This is actually not a table, but an inner SELECT aliased to a table name. The statement that is built and executed will look like this:

```sql
SELECT contract_courses._id AS _id, contract_courses.code AS code, ...
FROM (
    SELECT courses._id, courses.code, ..., CASE WHEN strftime('%s', 'now') * 1000 BETWEEN
    courses.start_date AND courses.end_date THEN 1 ELSE 0 END AS in_progress 
    FROM courses
) AS contract_courses
[WHERE <selection>]
[ORDER BY <sortOrder>]
```

The "Subquery Model" allows us to add the column that isn't in the database, thus reconciling the difference between the contract and the schema. You have complete control of the subquery--and thus the data source--that the caller will be selecting from, giving you the opportunity to add columns, hide columns, and alias columns however is necessary to meet your public API. "Subquery Models" are consequently very powerful; arguably, we could have used one for the Faculty entity as well.

#### Using ViewModel

For the Students entity, we want to do more or less that same thing we did with Courses, only this time we will create an actual SQLite view. Some queries will select from the view, while others may perform a join on the view, so this seems like a good choice. Let's start with the query for this view:

```sql
SELECT students._id AS _id, students.name AS name, students.enroll_date AS enroll_date,
    SUM(CASE WHEN course_completions.grade IS NOT NULL THEN courses.credits ELSE 0 END) AS
    credits_earned, AVG(course_completions.grade) AS gpa
FROM students
LEFT JOIN course_completions ON (students._id = course_completions.student_id)
INNER JOIN courses ON courses._id = course_completions.course_id
GROUP BY students._id;
```

This query joins three tables: students, courses, and course_completions. Only columns from the students table are kept since the others will be collapsed by the GROUP BY clause on students._id. Additionally, we are selecting two more columns that are computed by functions.

Here's our ModelSpec file: [ContractStudent spec](https://gist.github.com/jdkoren/05ef6d84573d515fbedd)

We also need to add this view to our database, which may require a version upgrade (note the addition of both a ```getViews()``` override and a new case in ```onUpgrade()```:

```java
public class UniversityDatabase extends AbstractDatabase {
    public static final int VERSION = 2;

    ...

    @Override
    protected View[] getViews() {
        // add this for new installs
        return new View[] { ContractStudent.VIEW };
    }

     @Override
     protected boolean onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        switch(oldVersion) {
        case 1:
            // add this for upgrades from prior versions of the db
            tryCreateView(ContractStudent.VIEW);
        }
        return true;
    }
}
```

With the view created, queries on the Students URIs will behave exactly as the queries on Courses URIs do. We specify `ContractStudent.VIEW` as the data source for the builder and provide a ProjectionMap as before:

```java
public class UniversityProvider extends ContentProvider {
    ...

    private static final ProjectionMap STUDENTS_PROJECTION_MAP = new ProjectionMap();
    static {
        STUDENTS_PROJECTION_MAP.putAll(ContractStudent.PROPERTIES);
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        Query query = null;
        switch (URI_MATCHER.match(uri)) {
        	...
    	case STUDENTS: // content://authority/students
    		query = buildStudentsQuery(projection, selection, selectionArgs, sortOrder);
            break;
        case STUDENTS_ID: // content://authority/students/#
    		query = buildStudentsQuery(projection, selection, selectionArgs, sortOrder);
    		query.where(ContractStudent.ID.eq(ContentUris.parseId(uri));
            break;
        default:
            throw new UnsupportedOperationException("Unsupported uri: " + uri);
        }

        SquidCursor<?> cursor = databaseDao.query(null, query);
        return cursor;
    }

    ...

    private Query buildStudentsQuery(String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        ContentProviderQueryBuilder builder = new ContentProviderQueryBuilder()
                .setStrict(true)
                .setProjectionMap(STUDENTS_PROJECTION_MAP)
                .setDataSource(ContractStudent.VIEW);
        return builder.build(projection, selection, selectionArgs, sortOrder);
    }
}
```

#### Finishing up query()

The remaining queries can be implemented now using the existing constructs and some simple parsing of path segments of the URIs. One of the more interesting ones is STUDENTS_ID_COURSES, for which we have to make a join subquery to pass to the builder:

```java
public class UniversityProvider extends ContentProvider {
    ...

    private Query buildCoursesJoinCourseCompletionsQuery(String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        SqlTable subquery = Query.select(ContractCourse.PROPERTIES).selectMore(CourseCompletion.GRADE)
                .from(ContractCourse.SUBQUERY)
                .innerJoin(CourseCompletion.TABLE, CourseCompletion.COURSE_ID.eq(ContractCourse.ID))
                .as("subquery");
        ContentProviderQueryBuilder builder = new ContentProviderQueryBuilder()
                .setStrict(true)
                .setProjectionMap(COURSES_JOIN_COURSE_COMPLETIONS_PROJECTION_MAP)
                .setDataSource(subquery);
        return builder.build(projection, selection, selectionArgs, sortOrder);
    }
}
```

A more complete implementation of the provider can be seen here: [UniversityProvider.java](https://gist.github.com/jdkoren/32bc35c03df34d809145)

### Other CRUD operations

Before implementing these operations, think carefully about what data you want to make writeable by third parties. Consider using permissions in your AndroidManifest.xml to restrict who can invoke these operations. Also consider any relevant data validation or any side-effects of operations, such as updating rows in other tables. In the interest of demonstrating SquiDB's tools, we'll ignore those considerations for now.

#### Inserts

With our current contract, we have two things to keep in mind when performing inserts. First, we have contract columns which may not match column names in our tables. Second, we have contract columns for which there is no actual column in our tables. The latter is interesting because we may have a caller that tries to insert values for these columns, e.g. for the Student URI:

```java
ContentValues values = new ContentValues();
values.put(Students.NAME, "Bob");
values.put(Students.GPA, 10.0f);
```

Clearly a GPA of 10.0 is not feasible, but moreover we shouldn't allow a third party to directly manipulate a student's GPA in the first place. The same is true of a caller trying to insert a value for Courses.IN_PROGRESS from the contract.

Because we use an intermediary ViewModel or "Subquery Model" for these, we can handle both of the concerns outlined above. We simply create an instance of the ViewModel or "Subquery Model" and map it back to the actual model we want to insert.

```java
public class UniversityProvider extends ContentProvider {
    ...

    private DatabaseDao databaseDao;

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        TableModel model;
        switch (URI_MATCHER.match(uri)) {
        case FACULTY: { // content://authority/faculty
            FacultyMember newFaculty = new FacultyMember();
            newFaculty.setName(values.getAsString(Faculty.NAME));
            newFaculty.setDepartment(values.getAsString(Faculty.DEPARTMENT));
            model = newFaculty;
            break;
        }
        case STUDENTS: { // content://authority/students
            ContractStudent contractStudent = new ContractStudent(values);
            model = contractStudent.mapToModel(new Student());
            break;
        }
        case COURSES: { // content://authority/courses
            ContractCourse contractCourse = new ContractCourse(values);
            model = contractCourse.mapToModel(new Course());
            break;
        }
        default:
            throw new UnsupportedOperationException("Unsupported uri: " + uri);
        }

        if (databaseDao.createNew(model)) {
            Uri newUri = ContentUris.withAppendedId(uri, model.getId());
            getContext().getContentResolver().notifyChange(newUri, null);
            return newUri;
        }

        return null;
    }
}
```

In the STUDENTS case, we create a Student to insert by mapping from a ContractStudent built with the caller's ContentValues. If, for example, the ContentValues contained `Students.GPA` as a key, that's fine; the `mapToModel()` call will only transfer properties of the ViewModel (ContractStudent) that originate from the destination model (Student). The instance of Student will not have this value and we can proceed to insert it without fear. The COURSES case is handled the same way.

In FACULTY case, where the contract column names match the actual column names, we make a "safe" instance of FacultyMember to insert. If we want to start aliasing columns in the faculty table, it would be a good idea to start using a "Subquery Model" for that and treat inserts the same way as we do the other entities.

A more complete implementation of the provider can be seen here: [UniversityProvider.java](https://gist.github.com/jdkoren/32bc35c03df34d809145)

#### Updates

Updates are similar to inserts in that for some entities we will want to use .mapToModel() to transform the caller's ContentValues into a model we can work with directly. What makes this difficult however is that the caller's selection and selectionArgs are based on the contract column names, not the actual column names. Consider these sample cases:

```java
public class UniversityProvider extends ContentProvider {
    ...

    private DatabaseDao databaseDao;

    @Override
    public Uri update(Uri uri, ContentValues values, String selection, String[] selectionArgs) {
        int numUpdated;
        switch (URI_MATCHER.match(uri)) {
        case FACULTY: { // content://authority/faculty
            FacultyMember template = new FacultyMember();
            template.setName(values.getAsString(Faculty.NAME));
            template.setDepartment(values.getAsString(Faculty.DEPARTMENT));
            numUpdated = databaseDao.update(Criterion.fromRawSelection(selection, selectionArgs), template);
            break;
        }
        case STUDENTS: { // content://authority/students
            ContractStudent contractStudent = new ContractStudent(values);
            Student template = contractStudent.mapToModel(new Student());
            Query query = Query.select(ContractStudent.ID)
                    .from(ContractStudent.VIEW)
                    .where(Criterion.fromRawSelection(selection, selectionArgs));
            numUpdated = databaseDao.update(Student.ID.in(query), template);
            break;
        }
        case STUDENTS_ID: { // content://authority/students/#
            ContractStudent contractStudent = new ContractStudent(values);
            Student student = contractStudent.mapToModel(new Student());
            student.setId(ContentUris.parseId(uri));
            numUpdated = databaseDao.saveExisting(student) ? 1 : 0;
            break;
        }
        /* Other cases omitted */
        default:
            throw new UnsupportedOperationException("Unsupported uri: " + uri);
        }

        if (numUpdated > 0) {
            getContext().getContentResolver().notifyChange(uri, null);
        }
        return numUpdated;
    }
}
```

For FACULTY the contract names match the column names, so it's possible to update directly. Again we're creating a "safe" instance of the FacultyMember, as we did with inserts, to prevent potential mistakes or exploits. For the other entities this isn't necessary because .mapToModel() will only map back valid column names. However, in those cases we have to reconcile which rows should be updated.

For STUDENTS, because the caller's selection is based on columns of the view, we cannot simply update the table directly. Instead we select the set of IDs from that view to determine the rows that get updated. Alternatively, you could run this query separately and delete rows individually; such an approach would be ideal for situations where individual deletes can have side effects.

For URIs that match a single row, we've made a conscious decision to base the update on the ID from the URI and call ```databaseDao.saveExisting()```, ignoring the caller's selection because it doesn't seem sensible to have a selection with such a URI. Your provider may have different semantics, and that's fine; you can always combine Criterions if necessary and use ```databaseDao.update()```.

A more complete implementation of the provider can be seen here: [UniversityProvider.java](https://gist.github.com/jdkoren/32bc35c03df34d809145)

#### Deletes

Deletes can be handled using similar patterns as the ones used for updates. Here are the same three cases that were demonstrated in updates:

```java
public class UniversityProvider extends ContentProvider {
    ...

    private DatabaseDao databaseDao;

    @Override
    public Uri delete(Uri uri, String selection, String[] selectionArgs) {
        int numDeleted;
        switch (URI_MATCHER.match(uri)) {
        case FACULTY: { // content://authority/faculty
            numDeleted = databaseDao.deleteWhere(FacultyMember.class, Criterion.fromRawSelection(selection, selectionArgs));
        }
        case STUDENTS: { // content://authority/students
            Query query = Query.select(ContractStudent.ID)
                    .from(ContractStudent.VIEW)
                    .where(Criterion.fromRawSelection(selection, selectionArgs));
            numDeleted = databaseDao.deleteWhere(Student.class, Student.ID.in(query));
            break;
        }
        case STUDENTS_ID: { // content://authority/students/#
            long id = ContentUris.parseId(uri);
            numDeleted = databaseDao.delete(Student.class, id) ? 1 : 0;
            break;
        }
        ...
        default:
            throw new UnsupportedOperationException("Unknown uri: " + uri);
        }

        if (numDeleted > 0) {
            getContext().getContentResolver().notifyChange(uri, null);
        }
        return numDeleted;
    }
}
```

A more complete implementation of the provider can be seen here: [UniversityProvider.java](https://gist.github.com/jdkoren/32bc35c03df34d809145)

### Other considerations

For demonstrative purposes, the UniversityProvider sample code implements all operations for as many URIs as possible. In reality, you may not want to support all operations for all the entities. In particular, you may not want to allow deletes at all, or you may want to support them by way of "soft" deletes, where a row is marked as deleted somehow but is not actually removed.

One area that hasn't been discussed is how to modify the ```course_completions``` table. We've already decided that this table should not be visible to the outside world, so the public contract should never contain information about it, but we may still want to perform read or write operations on that table through the ContentProvider. In that case, we should use permissions to protect URIs that map to that table. Additionally, there are numerous other operations that would alter this table's data as a side effect, such as updating or removing a course. For now we will leave those implementations as an exercise to the reader.