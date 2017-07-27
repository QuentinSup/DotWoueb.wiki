# Dbi delete functions

## Quick use

For this example, we wan't to delete an entry from the 'user' table.

```php
$doc = $db -> factory("user");
$doc -> id = 1; // The primary key
if($doc -> delete()) {
   // Success
}
```

> DELETE FROM user WHERE id = 1;

## Methods

### delete($whereAdd = null, $values = null)
+ whereAdd: use to specify an SQL Where part in addition.
+ values: use to set values before do the request.

The _delete_ method return true if success.

> If no primary key and not where addition is is defined, the processor will throw an exception to prevent unobvious mass deletion. To disable this control, user setForEachRow(false) before call the delete method.