The _ary_ acccessor has functions to help use of arrays.

# Quick use

## import

```php
use dw\accessors\ary;
```

## Methods

### static &get(mixed array, mixed name, defaultValue = null, formatFunction = null, autoset = false)

Use get() to get a value from an array.

+ array : could be a squential or an associative array
+ name : could be an index or a key
+ defaultValue : is the value returned if there is no value set
+ formatFunction : is the function to call to format the returned value
+ autoset : if true and the value does not exists, auto set the array with the _defaultValue_

Example : use with a sequential array

```php
$fruits = array("lemon", "orange", "apple", "ananas");
$fruit = ary::get($fruits, 0);
```
> $fruit is 'lemon'

Example : use with an associative array

```php
$fruits = array("lem" => "lemon", "ora" => "orange", "app" => "apple", "ana" => "ananas");
$fruit = ary::get($fruits, 'ora');
```
> $fruit is 'orange'

Example : use with an associative array (and an index)

```php
$fruits = array("lem" => "lemon", "ora" => "orange", "app" => "apple", "ana" => "ananas");
$fruit = ary::get($fruits, 2);
```
> $fruit is 'apple'

### static set(array, mixed name, value)

Use set() to set a new value into the array.

+ array : the array to be modified
+ name: the key or the index
+ value : the value to set

Example : use with a sequential array

```php
$fruits = array("lemon", "orange", "apple", "ananas");
ary::set($fruits, 0, "banana");
```
> $fruits is array("banana", "orange", "apple", "ananas")

Example : use with an associative array

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
ary::set($fruits, "lem", "banana");
```
> $fruits is array("lem" => "banana", "ora" => "orange")

### static push(array, values)

Use push() to update multiple values

+ array : the array to be modified
+ values : a set of values

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
ary::push($fruits, array("ban" => "banana"));
```
> $fruits is array("lem" => "lemon", "ora" => "orange", "ban" => "banana")

### static keys(array)

Use keys() to return a set of keys

+ array : the array

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
$keys = ary::keys($fruits);
```
> $keys is array("lem", "ora")

### static keyAt(mixed array, index)

Use keyAt() to return the key at an offset position

+ array : the array

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
$key = ary::keyAt($fruits , 1);
```
> $key is "ora"

### static is_set(mixed array, index)

Use is_set() to test if the name exists into the array

+ array : the array
+ name : key or index

Example : use with an associative array

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
$b = ary::is_set($fruits, "lem");
```
> $b is true

Example : use with a sequential array

```php
$fruits = array("lemon", "orange");
$b = ary::is_set($fruits, 0);
```
> $b is true

### static exists(mixed array, mixed value)

Use exists() to test if the name or the index exists into the array

+ array : the array
+ value: key or value

Example : use with an associative array

```php
$fruits = array("lem" => "lemon", "ora" => "orange");
$b = ary::exists($fruits , "lem");
```
> $b is true

Example : use with a sequential array

```php
$fruits = array("lemon", "orange");
$b = ary::exists($fruits, "lemon");
```
> $b is true