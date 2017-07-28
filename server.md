The _server_ acccessor has functions to help use of $_SERVER global var.

# Quick use

## import

```php
use dw\accessors\server;
```

## Methods

### :star: static get(name, defaultValue = null, formatFunction = 'trim')

Use get() to get a value from the $_SERVER global var.

+ name : the request parameter name
+ defaultValue : if there is no value set for the parameter
+ formatFunction : is the function to call to format the returned value (default is trim())

Example :

```php
$name = server::get('name');
```
> Return the value of the request parameter 'name'

### static is_set(name)

Use is_set() to check if the parameter is set into $_SERVER.

+ name : the server parameter

Example :

```php
$b = server::is_set('HTTP_HOST');
```

### static set(name, value)

Use set() to set a value to the $_SERVER global var.

+ name : the request parameter name
+ value : the value

Example :

```php
server::set('HTTP_HOST', 'localhost');
```
> $_SERVER['HTTP_HOST'] is 'localhost'