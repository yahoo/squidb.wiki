### Setting up the SquiDB code generator
The SquiDB code generator uses the Java Annotation Processing Tool, or APT. You're probably already familiar with APT, even if you don't know it--it's used by a variety of popular projects, including Square's dependency injector [Dagger](http://square.github.io/dagger/).

For enabling APT code generation in your project, we recommend using [this gradle plugin](https://bitbucket.org/hvisser/android-apt). The plugin is easy to apply to your project:

```gradle
buildscript {
    repositories {
        mavenCentral()
    }

    dependencies {
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.4'
        ...
    }
}

apply plugin: 'com.neenbedankt.android-apt'

dependencies {
    compile project(':squidb')
    compile project(':squidb-annotations')
    apt project(':squidb-processor')
}
```

As you can see, you will need the squidb and squidb-annotations project as compiled dependency, but you only need to depend on the squidb-processor project with the apt plugin. This will prevent the processor from being included in your final apk, since it is only needed/relevant at compile time.

### Using code generator plugins
Most users will not need to use code generator plugins. However, for those who do, setting them up in your build process is pretty easy. Like SquiDB, plugins will probably consist of three projects--a core module, a set of annotations, and the compile-time code generator. You can apply code generator plugins using the same principle in your gradle file as you did for the SquiDB project itself:

```gradle
dependencies {
    compile project(':squidb') // SquiDB main project
    compile project(':squidb-annotations') // SquiDB annotations project
    apt project(':squidb-processor') // SquiDB code generator

    compile project(':squidb-jackson-plugin') // Jackson plugin code module
    compile project(':squidb-jackson-annotations') // Jackson plugin annotations
    apt project(':squidb-jackson-compiler') // Jackson plugin compile-time code generator
}
```

***
See also:
* [Writing plugins for custom data types](https://github.com/yahoo/squidb/wiki/Writing-plugins-for-custom-data-types)
