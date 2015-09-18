SquiDB provides various options and APIs to give you a greater degree of control over the code generation process. There are compile-time flags you can set in your build.gradle to disable some default behaviors, or you can write plugins to generate additional code for an even greater degree of control.

### Compile-time options
SquiDB supports the following options to alter the default code generation behavior:
* `disableDefaultConstructors`: this option disables the four default constructors generated in each model class
* `disableImplements`: this option disables processing of the @Implements annotation
* `disableModelMethod`: this option disables processing of the @ModelMethod implementation, as well as the copying of instance and static methods from the model spec to the generated model class
* `disableConstantCopying`: this option disables the copying of unhandled public static final fields from the model spec to the generated model as constants
* `disableDefaultContentValues`: this option disables the in-memory default content values used as for fallback values in empty models
* `disableGettersAndSetters`: this option disables the default getters and setters that are generated for each column in the model

Most users will not need to use these options unless they are specifically concerned with keeping their method count down or if they want to reimplement similar functionality using their own plugins. To use any of these options, you can declare them in the apt.arguments configuration of your build.gradle:

```gradle
apt {
    arguments {
        // Use a comma-separated list
        squidbPlugins 'disableDefaultContentValues,disableGettersAndSetters'
        squidbPlugins '<comma separated plugin list>'
    }
}
```

Also see [Adding SquiDB as a dependency: Using code generator plugins](https://github.com/yahoo/squidb/wiki/Adding-SquiDB-as-a-dependency#Using-code-generator-plugins) for instructions on how to integrate plugins with the build process.

### Writing code generation plugins
Users can also write plugins that add to the code generation process. Plugins are implemented as small jar files containing a subclass of `Plugin`, and can add code before, during, or after any of the several phases that code generation goes through. Plugins are also given an opportunity to handle fields declared in model specs if they want to define custom logic for property generation.

#### Available hooks
Model generation is divided into several distinct phases:
1. Class declaration (class name, extends, implements)
2. Schema declaration
3. Constructor declarations
4. Method declarations
5. Model helpers (for parcelable, ViewModel mapping, etc.)
6. Other code/helpers

The `Plugin` class contains hooks allowing code to be added to the model before, during, or after these phases. Available hooks include:
* `addInterfacesToImplement`: for adding interfaces to the class definition
* `beforeEmitSchema`: for generating code before the table schema declarations (constants often go here)
* `afterEmitSchema`
* `emitConstructors`
* `beforeEmitMethods`, `emitMethods`, and `afterEmitMethods`
* `emitAdditionalJava`: called as the final step before the class declaration is closed

#### Examples
Much of the core functionality of the code generator has been implemented as a collection of default plugins. See the classes in the [plugins package](https://github.com/yahoo/squidb/tree/master/squidb-processor/src/com/yahoo/squidb/processor/plugins/defaults) for examples of how to implement plugins.

### Handling custom fields in the model spec
Plugins can also define custom handling for fields in a model spec, or add additional columns to the model that don't directly correspond to a field in the spec.

#### Handling custom field types
[NEED TO WRITE SOMETHING HERE]

#### Adding additional columns
Plugins can also add column definitions to models that don't correspond to a field in the spec itself using the `afterProcessVariableElements` hook. For example, one could imagine that certain tables in a database would correspond to remote entities on a server, with their own remote guids. A plugin could define an additional annotation @Syncable, and add a `REMOTE_GUID` field to any model specs annotated with @Syncable:

```java
public class SyncablePlugin extends Plugin {

    private final boolean isSyncable;

    public SyncablePlugin(ModelSpec<?> modelSpec, PluginEnvironment pluginEnv) {
        super(modelSpec, pluginEnv);
        isSyncable = modelSpec.getModelSpecElement().getAnnotation(Syncable.class) != null;
    }

    @Override
    public void afterProcessVariableElements() {
        if (isSyncable) {
            modelSpec.addPropertyGenerator(new BasicStringPropertyGenerator(modelSpec, "guid", utils));
        }
    }
}
```
This plugin would create a StringProperty GUID in any model annotated with @Syncable.
***

See also:
[Adding SquiDB as a dependency: Using code generator plugins](https://github.com/yahoo/squidb/wiki/Adding-SquiDB-as-a-dependency#Using-code-generator-plugins)
