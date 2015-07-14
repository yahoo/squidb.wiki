SquiDB supports Android 4.0 and above and has no dependencies, which means it does not use the support library. If your application supports older versions of Android than 4.0, you can use SquiDB with just a few small changes.

## Porting SquidCursorLoader

You can use SquidCursorLoader with the support library versions of the Loader framework without forking SquiDB and importing the source. Simply copy the [source](https://github.com/yahoo/squidb/blob/master/squidb/src/com/yahoo/squidb/utility/SquidCursorLoader.java) for SquidCursorLoader into your app, change the class name to prevent confusion (we'll call it SquidSupportCursorLoader), and change the following import declarations to use the android.support.v4 classes:

```diff
-import android.content.AsyncTaskLoader;
 import android.content.Context;
 import android.net.Uri;
+import android.support.v4.content.AsyncTaskLoader;
```

## Adding support as a dependency

If you are forking SquiDB and want to make it compile with the support library, add the dependency and update the AndroidManifest:

build.gradle
```diff
+dependencies {
+   compile "com.android.support:support-v4:21.0.+"
+}
```

AndroidManifest.xml:
```diff
-<uses-sdk android:minSdkVersion="14" />
+<uses-sdk android:minSdkVersion="8" /><!-- or whatever your minSdk is -->
```

For Eclipse projects, you can right-click the squidb project and select _Android Tools > Add Support Library..._ from the menu. Alternatively, you can copy the support library jar to the `/libs` directory.

You will likely want to follow the steps in [Porting SquidCursorLoader](https://github.com/yahoo/squidb/wiki/Support-for-Pre-ICS#porting-squidcursorloader), but now you can do so inside the squidb project itself.

## Caveats
* Not all functions are available below API 14. For example, the ability to enable write-ahead logging or use beginTransactionNonExclusive() were added in API 11.
