### 

## Quick use

### Execute an SQL statement

The query() function is the most flexible function to execute any SQL statement.

```php
$rec = $db -> query("SELECT * FROM user WHERE UPPER(lastName) = '{?}'", array("DOE"));

if($rec && $rec -> getNumRows() > 0) {
    $data = array();
    while($rec -> fetch()) { 
        $data[] = $rec -> firstName;
    }
}

```
> SELECT * FROM user WHERE UPPER(lastName) = 'DOE'

> Use {?} into the query string is safer to prevent SQL injection.

## Methods

### query($sql, $parameters)
+ $sql : the SQL statement
+ $parameters : the parameter to use into the statement

### update($entity, $attributes)
+ $entity : the name of the table entity to update
+ $attributes : the attribute to update and their values

```php
$rec = $db -> update("user", array("lastName" => "DOE", "id" => 1));

if($rec) {
    // Success
    if($rec -> getAffectedRows() > 0) {
        // Rows has been modified
    }
}
```
> UPDATE user SET lastName = 'DOE' WHERE id='1'

### insert($entity, $attributes)
+ $entity : the name of the table entity to update
+ $attributes : the attribute to update and their values

```php
$rec = $db -> insert("user", array("lastName" => "Doe", "firstName" => "Jhon"));

if($rec) {
    // Success
    if($rec -> getAffectedRows() > 0) {
        // Rows has been inserted
    }
}
```
> INSERT INTO user(firstName, lastName) VALUES('Jhon', 'DOE')

### delete($entity, $attributes, $whereAdd = null)
+ $entity : the name of the table entity to update
+ $attributes : the attribute to update and their values
+ $whereAdd : SQL WHERE statement in addition

```php
$rec = $db -> delete("user", array("id" => "1"));

if($rec) {
    // Success
    if($rec -> getAffectedRows() > 0) {
        // Rows has been deleted
    }
}
```
> DELETE FROM user WHERE id = '1'