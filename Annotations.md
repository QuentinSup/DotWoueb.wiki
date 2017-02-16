# @Mapping
Mapping can be used into controller to set the route

* value The path
* method The HTTP method to accept (GET, PUT, POST, DELETE, PATCH, etc...)
* consumes The content type to deal with
* produces The content type for the response

# @Autowire
Autowire annotation can be used to autoset static property of a class

### logger

``/**``
  ``* @Autowire("logger")``
  ``*/``
  ``public static $log;``



### connector

``/**``
  ``* @Autowire(value = 'connector', name = 'db')``
  ``*/``
  ``public static $db;``


``/**``
  ``* @Autowire(value = "smtp")``
  ``*/``
  ``public static $email;``


