### 

## Quick use

### Execute an SQL statement

The query() function is the most flexible function to execute any SQL statement.

```php
$rec = $db -> query("SELECT * FROM user WHERE UPPER(lastName) = '{?}'", array("DOE"));

if($rec -> getNumRows() > 0) {
    $data = array();
    while($rec -> fetch()) { 
        $data[] = $rec -> firstName;
    }
}

```
> SELECT * FROM user WHERE UPPER(lastName) = 'DOE'

> Use {?} into the query string is safer to prevent SQL injection.

## Methods