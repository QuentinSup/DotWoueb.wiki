# @Mapping
Mapping can be used into controller to set the route

* value The path
* method The HTTP method to accept (GET, PUT, POST, DELETE, PATCH, etc...)
* consumes The content type to deal with
* produces The content type for the response

See [Mapping Annotation](Mapping-Annotation)

# @Autowire
Autowire annotation can be used to autoset static property of a class

### logger

```php
/**
  * @Autowire("logger")
  */
  public static $log;
```


### connector

```php
/**
  * @Autowire(value = 'connector', name = 'db')
  */
  public static $db;
```

```php
/**
  * @Autowire(value = "smtp")
  */
  public static $email;
```


