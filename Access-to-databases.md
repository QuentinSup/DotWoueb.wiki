To connect to a db, you need to specify a connector into app web-inf/config.xml

### Add connector to config.xml

```xml
    <connectors>
        <connector name="db" type="dbi" dsn="mysqli://user:password@host:port/database" autoconnect="1" />
    </connectors>
```

* **name**: A custom name to access the connector into the code
* **type** : specify the database connector to use (need to be 'dbi')
* **dsn** : the string dsn to access the database (mysqli is used to access mysql databases)
* **autoconnect** : set "1" to auto initialize the connection to the database (recommanded). You can use "0" but in this case the connection need to be set manually

### Access to the database object

Then, you cann access to the database connection using

```php
use dw\dwFramework as dw;

$db = db::App() -> getConnector("db");
```

### Use the table factory

```php
$doc = $db -> factory("documents");
```

### Get a record

This will find record where 'id' value is '1'

```php
    $doc -> id = "1"; $doc -> find();
```

or

```php
    $doc -> find(array("id" => "1"));
```

### List records

```php
    $doc -> find();
    do { 
        echo $doc -> id; 
    } while($doc -> fetch());
```

## Methods

### find()

Arguments:
* **$values**: an array of values to initialize properties (default null)
* **$orderBy**: the SQL part of orderBy (default null)
* **$fetch**: Set **true** to autofetch first record (default true)
* **$offset**: The SQL offset value (default null)
* **$limit**: The SQL limit value (default null)
* **$where** : Optional SQL string to clause WHERE (default null)

return **true** if there is more than one record found

###  select()

Alternative to find() with $fetch set to true and $values to null
 
Arguments:
* **$where**: Optional SQL string to clause WHERE (default null)
* **$orderBy**: the SQL part of orderBy (default null)
* **$offset**: The SQL offset value (default null)
* **$limit**: The SQL limit value (default null)

###  select()

Alternative to find() with $fetch set to true and $values to null
 
Arguments:
* **$where**: Optional SQL string to clause WHERE (default null)
* **$orderBy**: the SQL part of orderBy (default null)
* **$offset**: The SQL offset value (default null)
* **$limit**: The SQL limit value (default null)

### plist()

Alternative to find() with $fetch set to false

Arguments:
* **$orderBy**: the SQL part of orderBy (default null)
* **$offset**: The SQL offset value (default null)
* **$limit**: The SQL limit value (default null)
* **$where**: Optional SQL string to clause WHERE (default null)

### all()

Alternative to list().
CAUTION : IF NO FILTER IS SPECIFIED, all() WILL EXPLICITELY RETURN THE ENTIRE ENTRIES OF THE TABLE

Arguments:
* **$orderBy**: the SQL part of orderBy (default null)
* **$offset**: The SQL offset value (default null)
* **$limit**: The SQL limit value (default null)
* **$where**: Optional SQL string to clause WHERE (default null)

### lfind()

Alternative to find() with $fetch set to true, $where to null and $values to null

Arguments:
* **$limit**: The SQL limit value (default null)
* **$offset**: The SQL offset value (default null)
* **$orderBy**: the SQL part of orderBy (default null)

## fetch()

Use this method to access to the next record and fetch values to the current object

```
    do {
        // do stuff
    } while($doc -> fetch());
```

return **false** is there is no more record

## N()

This method return the number of records found