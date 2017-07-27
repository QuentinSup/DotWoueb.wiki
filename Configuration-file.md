The XML project configuration file 'config.xml' is located into the projet 'web-inf' directory.

It contains XML tags that can be used to configure de project.

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<application>
    <about>
        <name />
        <author />
        <version />
        <description />
    </about>
    <properties />
    <config>
        <application />
        <connectors />
        <interceptors />
        <security />
    </config>
    <plugins />
</application>
```

## _about_ section

This section contains meta informations on the project.

## _properties_ section

List of custom property that could be used into the project.

```xml
<properties>
    <property name="prop1">value</property>
    <property name="prop2">value</property>
</properties>
```
```php
dw:App() -> getProperty('prop1');
dw:App() -> getProperty('prop2', 'defaultValue');
```

## _config_ section

This section contains the following sections and tags :

### The _application_ tag

This tag contains attributes : 
+ run : set to "0" during the devlopment, "1" when the project is deployed in production
+ lang : language to use
+ ns : the namespace name for autoloader. By default, use the name of the project directory.

### The _connectors_ section

A list of connector definition.
The attributes of each connector depends of the connector.

See the [connectors section](Connectors)

### The _interceptors_ section

A list of interceptor definition.
The attributes of each interceptor depends of the interceptor.

See the [interceptors section](Interceptors)

### The _security_ section

A list of security adapters.

See the [security adapters section](Security-adapters)

## The _plugins_ section

A list of plugins.

See the [plugins section](Plugins)