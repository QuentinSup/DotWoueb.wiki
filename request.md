The _request_ acccessor has functions to help use of $_REQUEST global var.

# Quick use

## import

```php
use dw\accessors\request;
```

## Methods

### :star: static get(name, defaultValue = null, formatFunction = 'trim')

Use get() to get a value from the $_REQUEST global var.

Note : the returned value is decoded using urldecode().

+ name : the request parameter name
+ defaultValue : if there is no value set for the parameter
+ formatFunction : is the function to call to format the returned value (default is trim())

Example :

```php
$name = request::get('name');
```
> Return the value of the request parameter 'name'

### static set(name, value)

Use set() to set a value to the $_REQUEST global var.
Return the value encoded.

Note : the value is encoded using urlencode().

+ name : the request parameter name
+ value : the value

Example :

```php
request::set('name', 'Jhon');
```
> $_REQUEST['name'] is 'Jhon'


### :star: static is_set(name)

Use is_set() to check if the parameter is set into $_REQUEST.

+ name : the request parameter name

Example :

```php
$b = request::is_set('name');
```

### :star: static &getRequestFile(name)

Use getRequestFile() to retrieve an uploaded file

+ name : the request parameter file name

Example :

```php
$uploadedFile = request::getRequestFile('file');
```

