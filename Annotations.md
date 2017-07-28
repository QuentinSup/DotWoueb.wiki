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
  * @Autowire(value = "connector", name = 'smtp')
  */
  public static $smtp;
```
### session

```php
/**
  * @Autowire(value = "session")
  */
  public static $session;
```

# @Security
Use Security to control accesses to resources.

```php
/**
  * @Mapping(value = 'adminPage')
  * @Security(value = 'basic')
  */
  public function showAdminPage() {}
```

# @DatabaseEntity
Use DatabaseEntity to autoset a static property by an instance of a dbi entity.

```php
 /**
  * @DatabaseEntity(value = "user")
  */
  public static $userEntity;
```

```php
 /**
  * @DatabaseEntity(value = "user", dbname="db1")
  */
  public static $userEntity;
```