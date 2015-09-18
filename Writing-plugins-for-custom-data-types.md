## Supporting custom data types
In some cases, you may want to store data/objects in your database that aren't one of the basic SQLite types. The SquiDB code generator is built with an architecture that allows developers to write simple plugins that can be registered at compile time to generate custom getters and setters for arbitrary data types in your model specs. We will outline a simple example here, but for a complete plugin implementation, see the example [Jackson plugin](https://github.com/yahoo/squidb/tree/master/squidb-jackson-plugin) that supports serializing maps and lists.

## Implementing a plugin
Regardless of your custom data type, you will need to serialize it to one of the basic types supported by SQLite--a number, string, or byte[]. Your custom data column will therefore be represented under the hood by one of the standard Property types, e.g. StringProperty, BlobProperty, etc.

Your plugin will probably be easiest to write if you first create a class with two static methods, one for serializing your custom data type into a model and one for deserializing it. Here's the basic pattern:

```java
// Assuming your custom data type is serialized to a String
public static class CustomDataPluginSupport {

    public static CustomData getCustomData(AbstractModel fromModel, StringProperty property) {
        // The transitory values are purposed as a cache, so
        // deserialization only needs to happen once
        if (!model.checkTransitory(property.getName()) {
            CustomData myData = null;
            if (model.containsValue(property)) {
                myData = parseCustomDataFromString(model.get(property));
            }
            model.putTransitory(property.getName(), myData);
            return myData;
        }
        return (CustomData) model.getTransitory(property.getName());
    }

    public static void setCustomData(AbstractModel intoModel, StringProperty property, CustomData data) {
        String serializedData = null;
        if (data != null) {
             serializedData = serializeCustomDataToString(data);
        }
        model.set(property, serializedData);
        model.putTransitory(property.getName(), data); // Pre-warm the transitory cache
    }
}
```

Your code generator plugin will now be able to generate getter and setter code that delegates to these methods more easily.

### PluggablePropertyGeneratorFactory
All SquiDB code generator plugins needs to define a class that extends from PluggablePropertyGeneratorFactory. This class is responsible for declaring to the code generator that it wants to handle specific fields encountered in ModelSpec classes and for constructing the PropertyGenerators that handle those fields.

PluggablePropertyGeneratorFactory classes must implement two abstract methods:
```java
public abstract boolean canHandleElement(VariableElement e, DeclaredTypeName elementType,
    ModelSpec modelSpec);

public abstract PropertyGenerator getPropertyGenerator(VariableElement e,
    DeclaredTypeName elementType, DeclaredTypeName modelClass);
```

VariableElement is used by the Java annotation processing tool to represent a field at compile time--refer to the [Javadocs](http://docs.oracle.com/javase/7/docs/api/javax/lang/model/element/VariableElement.html) for more information. DeclaredTypeName is a proprietary representation of a class and its generic arguments at compile time designed for easy traversal. ModelSpec is the model spec annotation the owning class was annotated with.

To make it easy for these factories to recognize the fields they should handle and prevent other plugins from accidentally claiming the fields first, we recommend creating an annotation that you can bundle with your plugin--users can annotate fields they want handled by your plugin with this annotation, and your factory can ignore all fields that are not so annotated:

```java
// Custom annotation for your data type
@Target(ElementType.FIELD)
public @interface CustomDataProperty {}
```

A complete implementation of your factory subclass would look something like this:
```java
public class CustomDataPropertyGeneratorFactory extends PluggablePropertyGeneratorFactory {

    private static final DeclaredTypeName CUSTOM_DATA
        = new DeclaredTypeName("com.mypackage.CustomData");

    public CustomDataPropertyGeneratorFactory(AptUtils utils) {
        super(utils);
    }

    @Override
    public boolean canHandleElement(VariableElement e, DeclaredTypeName elementType,
        ModelSpec modelSpec) {
        if (e.getAnnotation(CustomDataProperty.class) == null) {
            return false;
        }
        if (modelSpec.isSubquery() || modelSpec.isView()
            || !AptUtils.isEmpty(modelSpec.inheritsFrom())) {
            return false; // Only handle basic table models
        }
        if (CUSTOM_DATA.equals(elementType)) {
            return true;
        }
    }

    @Override
    public PropertyGenerator getPropertyGenerator(VariableElement element,
        DeclaredTypeName elementType, DeclaredTypeName modelClass) {
        // We'll describe PropertyGenerators below
        return new CustomDataPropertyGenerator(element, elementType, modelClass, utils);
    }
}
```

### PropertyGenerator
PropertyGenerator subclasses are responsible for writing the actual code that goes into your model classes. While you can implement your own PropertyGenerators from scratch, we recommend subclassing on of the built-in BasicPropertyGenerator classes that have default implementations of nearly all the important methods. A BasicPropertyGenerator subclass exists for each basic type--BasicStringPropertyGenerator, BasicLongPropertyGenerator, etc., so you can just pick the one that corresponds to the data type you're serializing your custom data with and start with that.

Let's continue our CustomData example. We've already decided to serialize our data to a String, so we'll subclass BasicStringPropertyGenerator:

```java
public class CustomDataPropertyGenerator extends BasicStringPropertyGenerator {
    ...
}
```

There are a few methods we'll need to override: getTypeForGetAndSet, registerAdditionalImports, writeGetterBody, and writeSetterBody. getTypeForGetAndSet defines what object we want to get and set in our generated accessors. By default, it would be String, but in our case we want it to be CustomData. registerAdditionalImports defines what classes you want to import to support your generated code, and the write body methods generate the actual implementation of the accessors--that's where your static class you wrote up in step 1 will come in! It looks like this:

```java
public class CustomDataPropertyGenerator extends BasicStringPropertyGenerator {

    private final DeclaredTypeName elementType;
    private static final DeclaredTypeName CUSTOM_DATA_PLUGIN_SUPPORT
        = new DeclaredTypeName("com.mypackage.CustomDataPluginSupport");

    public CustomDataPropertyGenerator(VariableElement element, DeclaredTypeName elementType,
        DeclaredTypeName modelClass, AptUtils utils) {

        super(element, modelClass, utils);
        this.elementType = elementType;
    }

    @Override
    protected void registerAdditionalImports(Set<DeclaredTypeName> imports) {
        super.registerAdditionalImports(imports);
        imports.add(CUSTOM_DATA_PLUGIN_SUPPORT);
    }

    @Override
    protected DeclaredTypeName getTypeForGetAndSet() {
        return elementType;
    }

    @Override
    protected void writeGetterBody(JavaFileWriter writer) throws IOException {
        Expression body = Expressions.staticMethod(CUSTOM_DATA_PLUGIN_SUPPORT,
            "getCustomData", "this", propertyName).returnExpr();
        writer.writeStatement(body);
    }

    @Override
    protected void writeSetterBody(JavaFileWriter writer, String argName) throws IOException {
        Expression body = Expressions.staticMethod(CUSTOM_DATA_PLUGIN_SUPPORT,
            "setCustomData", "this", propertyName, argName);
        writer.writeStatement(body);
        writer.writeStringStatement("return this");
    }
}
```

The generated getter and setter in the model class will look like this:
```java
public CustomData getCustomDataField() {
    return CustomDataPluginSupport.getCustomData(this, CUSTOM_DATA_PROPERTY);
}

public MyModel setCustomDataField(CustomData data) {
    CustomDataPluginSupport.setCustomData(this, CUSTOM_DATA_PROPERTY, data);
    return this;
}
```

See the apt-utils documentation for more information on how writing expression works and for more advanced options.

***
See also:
* [Using code generator plugins](https://github.com/yahoo/squidb/wiki/Adding-SquiDB-as-a-dependency#using-code-generator-plugins)
* For a sample field handling plugin: [SquiDB Jackson plugin](https://github.com/yahoo/squidb/tree/master/squidb-jackson-plugin)
