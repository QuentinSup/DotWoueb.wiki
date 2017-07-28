The framework use a custom route map to route request to methods.

## Add route

The route mapping is easy to build with the @Mapping into controllers, and it is the good way to do it.

```php
/**
 * @Mapping(value = '/', method = "get")
 */
public function index(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {			
    /// ...
}
```
> See [Mapping annotation](Mapping-annotation)

But it is also possible to do it by code implementation.
```php
function __index() {
   // ...
}

$routeMap = dw::App() -> getRouteMap();
$routeMap -> addRoute("/", "__index", "get");
```

### Path variables

The route could contains path variables.
A path variable start by ':'.

```php
/**
 * @Mapping(value = '/:page', method = "get")
 */
public function page(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {			
    $page = $request -> Path('page');
    // ...
}
```
> $page contains the value of the path parameter ':page'

### Optional path variables

a path variable could be set as optional, using '?'.

```php
/**
 * @Mapping(value = '/:page?', method = "get")
 */
public function page(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {			
    $page = $request -> Path('page');
    // ...
}
```
> The methods is called by '/' or '/index'

## Route priority

The priority of a route depends on different parameters : 
1. The deep (number of level determinated by '/')
2. The variability (number of path variables)
3. The optionality (number of optional path variables)
4. The details (more a route is detailed, higher is its priority)

This rules determine a score for each route : higher is the score, prior it is.

### The deep

The deep is determined by the number of levels separated by '/'.

```http
/
/main/page
/main//index/
/index
```
The final route map will determine this priority :
```http
/main/page
/main/index
/index
/
```
> Notice that double slashes and final slash are cleaned before resolve the score.

### The variability

The variability is determined by the number of path variables.

```http
/
/main/:page
/main/index
/main/index/users
/main/:page/users
/index
```
The final route map will determine this priority :
```http
/main/index/users
/main/:page/users
/main/index
/main/:page
/index
/
```

### The optionality

The optional path parameters is also taken account into the route score.

```http
/main/:page?
/main/:page
/main/index
/index
```
The final route map will determine this priority :
```http
/index
/main/index
/main/:page
/main/:page?
```

### The details

The details is the number of parameters set for the route.
For example, if the 'method' or the 'consumes' property is not explicitely set, the score will be lower.

***
More
+ [Mapping annotation](Mapping-annotation)
+ [dwRoute class](dwRoute)