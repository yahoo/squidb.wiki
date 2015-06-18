### Adding SquiDB as a dependency
SquiDB artifacts are currently hosted on the Yahoo Maven repository, with JCenter mirroring coming soon.

The SquiDB code generator uses the Java Annotation Processing Tool, or APT. You're probably already familiar with APT, even if you don't know it--it's used by a variety of popular projects, including Square's dependency injector [Dagger](http://square.github.io/dagger/).

For enabling APT code generation in your project, we recommend using [this gradle plugin](https://bitbucket.org/hvisser/android-apt). The plugin is easy to apply to your project by adding to your `build.gradle` file. A gradle file for a project that depends on SquiDB would look something like this:

```gradle
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.4'
        ...
    }
}

repositories {
    jcenter()
}

apply plugin: 'com.neenbedankt.android-apt'

dependencies {
    compile 'com.yahoo.squidb:squidb:1.0.0'
    compile 'com.yahoo.squidb:squidb-annotations:1.0.0'
    apt 'com.yahoo.squidb:squidb-processor:1.0.0'
}
```

As you can see, you will need the squidb and squidb-annotations project as compiled dependency, but you only need to depend on the squidb-processor project with the apt plugin. This will prevent the processor from being included in your final apk, since it is only needed/relevant at compile time.

The SquiDB artifacts are available via jCenter, so you will need to make sure you have `jcenter()` in your `repositories` block.

#### Using code generator plugins
Most users will not need to use code generator plugins. However, for those who do, setting them up in your build process is pretty easy. Like SquiDB, plugins will probably consist of three projects--a core module, a set of annotations, and the compile-time code generator. You can apply code generator plugins using the same principle in your gradle file as you did for the SquiDB project itself:

```gradle
dependencies {
    compile 'com.yahoo.squidb:squidb:1.0.0' // SquiDB main project
    compile 'com.yahoo.squidb:squidb-annotations:1.0.0' // SquiDB annotations project
    apt 'com.yahoo.squidb:squidb-processor:1.0.0' // SquiDB code generator

    compile project(':squidb-jackson-plugin') // Jackson plugin code module
    compile project(':squidb-jackson-annotations') // Jackson plugin annotations
    apt project(':squidb-jackson-compiler') // Jackson plugin compile-time code generator
}

apt {
    arguments {
        squidbPlugins "com.yahoo.squidb.jackson.JacksonPropertyGeneratorFactory"
    }
}
```
Note how we also pass an argument to the `apt` process to declare any `PluggablePropertyGeneratorFactory` classes that should be included during annotation processing.

#### Building from source
If you choose to clone the squidb repository and build from source, most of the above steps remain the same. The first change is to add the required projects to your Android Studio workspace by declaring them in your `settings.gradle` file:

```
include ':squidb'
project(':squidb').projectDir = new File(settingsDir, '../path_to_cloned_root/squidb')
include ':squidb-annotations'
project(':squidb-annotations').projectDir = new File(settingsDir, '../path_to_cloned_root/squidb-annotations')
include ':squidb-processor'
project(':squidb-processor').projectDir = new File(settingsDir, '../path_to_cloned_root/squidb-processor')
```
Then in your build.gradle:
```
dependencies {
    compile project(':squidb')
    compile project(':squidb-annotations')
    apt project(':squidb-processor')
}

apt {
    arguments {
        squidbPlugins "com.yahoo.squidb.jackson.JacksonPropertyGeneratorFactory"
    }
}
```


***
See also:
* [Writing plugins for custom data types](https://github.com/yahoo/squidb/wiki/Writing-plugins-for-custom-data-types)