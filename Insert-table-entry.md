# Dbi insert functions

## Quick use

For this example, we wan't to insert a new entry into the 'user' table.

```php
$doc = $db -> factory("user");
$doc -> firstName = 'Jhon';
$doc -> lastName = 'Doe';
if($doc -> insert()) {
   // Success
}
```

> INSERT INTO use(firstName, lastName) VALUE('Jhon', 'Doe');

## Methods

### insert($values = null)
+ values: use to set values before do the request.

The _insert_ method return true if success.

### getLastInsertId()

When the primary key is an auto increment data, use this function to return the id generated.