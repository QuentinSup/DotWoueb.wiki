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

Use this method to access to the next record and fetch values to the current object.
Return **false** is there is no more record.

```php
do {
    // do stuff
} while($doc -> fetch());
```

## toArray()

Use this method to return an associative array with all the attributes of the current record and their values.

```php
$ary = array();
do {
    $ary[] = $doc -> toArray();
} while($doc -> fetch());
```

## fetchAll(mapFunction = null)

Use this method to return all the entries into an array list in one call.

+ mapFunction : an optional map function to filter records. Return nothing to ignore record, or return a different data.

```php
$set = $doc -> fetchAll();
```
is equivalent to
```php
$ary = array();
do {
    $ary[] = $doc -> toArray();
} while($doc -> fetch());
```

```php
function __map($data) {
   if($data['name'] == 'John') {
      return; // Ignore John record
   }
   $data['flag'] = 1; // Append new attribute
   return $data;
}

$set = $doc -> fetchAll("__map");
```

## export()

Use this method to return an independant object with all the attributes of the current record and their values.

see [dwObject](dwObject)

```php
$ary = array();
do {
    $rec = $doc -> export();
    $ary[] = $rec -> id;
} while($doc -> fetch());
```

## N()

This method return the number of records found