# Dbi update functions

## Quick use

For this example, we wan't to update an entry from the 'user' table.

```php
$doc = $db -> factory("user");
$doc -> id = 1; // The primary key
$doc -> firstName = 'Jhon';
$doc -> lastName = 'Doe';
if($doc -> update()) {
   // Success
}
```

> UPDATE user SET firstName = 'Jhon', lastName = 'Doe' WHERE id = 1;

## Methods

### update($whereAdd = null, $values = null)
+ whereAdd: use to specify an SQL Where part in addition.
+ values: use to set values before do the request.

The _update_ method return true if success.

> If no primary key and not where addition is is defined, the processor will throw an exception to prevent unobvious mass update. To disable this control, user setForEachRow(false) before call the update method.