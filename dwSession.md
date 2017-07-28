# dwRequestFile

This object is used to manipulate data into session.

## Quick use

```php
use dw\classes\dwSession;

$session = new dwSession();
$session -> userId = 1;
```
> Start session and add data

## Methods

### :star: getId()

Return current session id.

### start()

Clean current session and start a NEW one with a new session id.

### save()

Save the current data and release session lock.
Use it for concurrent access to the session.

### set(name, value)

Set or remove a data session.

+ name : name of the data
+ value : the value. If null, remove the data from session.

```php
$session -> set('userId', '1');
```
is equals to
```php
$session -> userId= '1';
```

### get(name, defaultValue = null)

Return a value from session.

+ name : name of the data
+ defaultValue : the default value

```php
$userId = $session -> get('userId');
```
is equals to
```php
$userId = $session -> userId;
```

### clear()

Clean data session.

### destroy()

Destroy current session.