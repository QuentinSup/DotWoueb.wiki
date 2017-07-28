The connectors are components interfaces with third parties.

Each connector is defined by a _type_ and a _name_

# DotWoueb connectors
## Dbi connector (DataBase interface)

The dbi connector is used to initialize and access to the database interface object, a powerfull component that offers methods to manipulate database entries.

```xml
<connectors>
    <connector name="db" type="dbi" dsn="..." />
</connectors>
```
```php
$db = dw::App() -> getConnector("db");
```

## Smtp connector

The smtp connector is used to send emails throught PHPMailer component.

```xml
<connectors>
    <connector name="smtp" type="smtp" from="..." smtp="" port="" />
</connectors>
```
```php
$smtp = dw::App() -> getConnector("smtp");
```

# Custom connector

You can also implements your own connector.

### Create a new class connector

Create a new class into the framework directory 'connectors/'.
In this example, the PHP file will be named '/connectors/CustomConnector.php'.

```php
<?php

namespace dw\connectors;

use dw\classes\dwConnectorInterface;

class CustomConnector implements dwConnectorInterface {

    public $attr;    

    public static function getName() {
         return "custom"; // Adapt the name for each custom connector (should be unique)
    }

    /**
     * Extract custom properties from the xml configuration tag
     */
    public function digestConfig($xml) {
        $this -> attr = (string)$xml -> attr;
    }
    
    /**
     * Add code to initialize data or actions before manipulate the connector
     */
    public function prepare() {
        //...
    }

    /**
     * Return the connector or a custom object for manipulation throught code implementation.
     */
    public function getInstance() {
        return $this;
    }
}
?>
```
> Take care about the class name must implements _dwConnectorInterface_ interface. If not, an error will be occured at initialization.

### Register the custom connector

Register the connector into the configuration file.
```xml
<connectors>
    <connector name="mycustom" type="custom" attr="value" />
</connectors>
```

### Manipulate the custom connector

You can now retrieve your custom connector instance from the code implementation.

```php
$customConnector = dw::App() -> getConnector("mycustom"); // use the 'name' attribute of xml configuration
$attr = $customConnecter -> attr;
```

## The dwConnectorInterface interface

### static getName()

This function have to return the identifier name of the connector.

### digestConfig(xml)

This method is called when the framework is loading the connector. The xml argument contains the XML Connector Tag of the configuration file.

### prepare()

This method is called when the framework is preparing objects for a request.

### getInstance()

This function has to return an object containing functions and methods of the third party component, or the connector itself if there is no specific component object to return.

Is is called when the code calls _getConnector(name)_;