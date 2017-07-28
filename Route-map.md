The framework use a custom route map to route request to methods.

The route mapping is easy to build with the @Mapping into controllers, and it is the good way to do it.

```php
/**
 * @Mapping(value = '/', method = "get")
 */
public function index(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {			
    /// ...
}
```

But it is also possible to do it by code implementation.
```php
function __index() {
   // ...
}

$routeMap = dw::App() -> getRouteMap();
$routeMap -> addRoute("/", "__index", "get");
```

***
More
+ [Mapping annotation](Mapping-annotation)
