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
$db = dw:App() -> getConnector("db");
```

## Smtp connector

The smtp connector is used to send emails throught PHPMailer component.

```xml
<connectors>
    <connector name="smtp" type="smtp" from="..." smtp="" port="" />
</connectors>
```
```php
$smtp = dw:App() -> getConnector("smtp");
```

