The interceptors could be used to do treatment before each request.

# Quick use

## Create a new interceptor

By convention, the interceptors PHP files may be into the directory '_interceptors/_' of the current project.

```php
<?php

namespace <project namespace>;

use dw\classes\dwInterceptorInterface;
use dw\classes\dwHttpRequest;
use dw\classes\dwHttpResponse;
use dw\classes\dwModel;

class myinterceptor implements dwInterceptorInterface {

    /**
     * When the interceptor is created
     */
    public function init() {

    }
	
    /**
     * Before the request
     */
    public function prepareRequest(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
	return true; // false will interrupt the treatment of the request
    }

    /**
     * Just before the treatment by a controller
     */
    public function processRequest(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
	return true; // false will interrupt the treatment of the request
    }

    /**
     * After the request
     */
    public function terminateRequest(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {

    }
}
?>
```

## Register the interceptor into configuration
```xml
<config>
    <interceptors>
        <interceptor name="myinterceptor"></interceptor>
    </interceptors>
</config>
```

That's it ! The interceptor will be automatically loaded by the framework;

# The dwInterceptorInterface interface

## init()

This function is called when the interceptor is loaded by the framework.


## prepareRequest(dwHttpRequest, dwHttpResponse, dwModel) 

This function is called before the treatment of a request.
Return true or nothing will continue the treatment.
Return false will stop the treatment.
