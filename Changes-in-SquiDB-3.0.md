SquiDB 3.0 brings one major change -- support for iOS using [Google's j2objc translation tool](http://j2objc.org/).

Note: SquiDB 3.0 is currently in beta. The full unit test suite is passing on Android and iOS, but we would welcome feedback/bug reports/etc., and the API is still subject to change until we deem the branch stable.

## Intro to j2objc
In the developer's words, "J2ObjC is an open-source command-line tool from Google that translates Java source code to Objective-C for the iOS (iPhone/iPad) platform". They explain all the capabilities of the tool much better than we could, so we highly recommend you check out their site and documentation for full details, but the gist is that it facilitates writing platform-independent business logic in a single Java library, which can then be run on both Android and iOS platforms.

When writing a cross-platform library, finding a good, robust mechanism for data storage that works regardless of platform can be daunting. The Android SQLite APIs depend heavily on Android OS features, and so the j2objc tool does not translate them.

SquiDB 3.0 introduces a new module, `squidb-ios`. This module includes a fork of the Android SQLite APIs that removes all OS-level dependencies but preserves the structure and behavior of those APIs -- and this fork CAN be translated by j2objc. SquiDB has been refactored to allow plugging in low-level SQLite modules suitable for one platform or the other (similar to how we enabled connecting to a non-stock SQLite build with SquiDB 2.0).

**TL;DR**: SquiDB can now be used as a SQLite database layer in a shared Java library on Android or iOS when using j2objc.

## Changes in SquiDB 3.0
Conceptually, little has changed in the public API of SquiDB 3.0. The changes center mostly around the fact that all Android-specific dependencies have been removed from the SquiDB core. For example, SquidCursor is no longer an instance of `android.database.Cursor`. Instead, it implements SquiDB's new `ICursor` interface, which is just a redeclaration of the majority of the Android Cursor interface in the SquiDB namespace.

### Interface changes
Classes and interfaces introduced in SquiDB 2.0 for binding to a custom SQLite build have been renamed and adjusted in SquiDB 3.0 to reflect their more general purposes as the interfaces to all low-level SQLite APIs. `SQLiteDatabaseWrapper` has been renamed to `ISQLiteDatabase`, and all methods with Android dependencies (e.g. those using `ContentValues`) have been removed from the interface. Similarly, `SQLiteOpenHelperWrapper` has been renamed to `ISQLiteOpenHelper`.

Default implementations of these interfaces are provided for both platforms as well as custom SQLite builds on Android, so you should not ever have to implement these interfaces yourself.

### SquidDatabase changes
A required abstract method has been added to SquidDatabase:
`ISQLiteOpenHelper createOpenHelper(String databaseName, OpenHelperDelegate delegate, int version)`.
This method is responsible for creating the component that binds to the low-level SQLite APIs. If you are only using the library on Android, you can simply return `new AndroidOpenHelper(context, databaseName, delegate, version)`, and you're done. (Or `new SQLiteBindingsOpenHelper` if connecting to a custom SQLite build on Android). If you are building a cross-platform library, you will need to write logic that returns an `AndroidOpenHelper` when on Android or an `IOSOpenHelper` when on iOS. Because the shared library can't depend on platform-specific components, you will probably need to inject or otherwise supply some kind of provider to your SquidDatabase subclass for creating the correct component. This is easier than it sounds in writing; see the SquiDB sample projects or tests for an example.

### Dependency changes
The SquiDB core module is now a standalone Java project that does not contain any low-level SQLite access code. In order to connect your SquidDatabase to SQLite, you will need to add a dependency on the `squidb-android` module for Android projects or the `squidb-ios` module for iOS projects. Upgrading won't increase your method count -- the `squidb-android` module merely extracts the Android-specific components from SquiDB 2.0.

The code generator also receives some updates to facilitate generating model objects that will work on either platform. By default, the code generator will now generate model objects with no Android-specific features (they will not implement Parcelable, work with ContentValues, etc.). If you don't care about these Android-specific features, you can use the code generator as-is with no additional configuration. If on the other hand you want to generate models that use these features for Android platforms, you can specify an option in your build.gradle's apt configuration:

```gradle
apt {
    arguments {
        squidbOptions 'androidModels'
    }
}
```
