# Dbi read functions

The database interface is dynamically generated using the remote database definition.

## Quick use

### Use the table factory

Use the factory to create an empty definition of the remote entity table.

```php
$doc = $db -> factory("documents");
```

### Get a record

This will find record where 'id' value is '1'

```php
$doc -> id = "1";
$doc -> find();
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