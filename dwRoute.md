# dwRoute

This object is used by the framework to manipulate a route.

## Methods

### getUri()

Return the route 'uri' property.

### getMethod()

Return the route 'method' property.

### getConsumes()

Return the route 'consumes' property.

### getProduces()

Return the route 'produces' property.

### getRouteFunction()

Return the route function to call.

### setRouteFunction(fn)

Set the route function to call.

+ fn : the function to call

### getDeep()

Return the deep of the route.

### getScore()

Calculate and retour the score of the route.

### isRouteMatch($uri, $method, $consumes, &$vars)

Determine if the arguments match with the routes.

+ uri : uri to match
+ method : method to match
+ consumes + consumes to match
+ vars : array filled with the path variables values

### static smoothuri($uri)

Normalize an uri (remove double slashes and add a final slash).

+ uri : the uri to normalize