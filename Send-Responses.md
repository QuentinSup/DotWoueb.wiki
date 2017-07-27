There is differents way to build a response with DotWoueb.

## Return a string

```php
/**
 * @Mapping(method = "get", value = "info")
 */
public showInfo(dwHttpRequest &$request, dwHttpResponse &$response, dwModel &$model) {
    return "info";
}

```

> This will return a 'text/html' response with a HTTP status code '200', and show "info" into the navigator. If an empty string is returned, the HTTP status code '201' is used.



## Return an array (as a JSON)

Please notice that the "produces" annotation property **MUST ** be set to "application/json" to work.

```php
/**
 * @Mapping(method = "get", value = "info", produces = "application/json")
 */
public showInfo(dwHttpRequest &$request, dwHttpResponse &$response, dwModel &$model) {
    return array("data" => "info");
}

```

> This will convert the array into a valid JSON string, and return an 'application/json' response with a HTTP status code '200'.



## Return a status code

When using REST convention, it will be usefull to simply return a status code (without data). To do it, only return the status code.

```php
use dw\enums\HttpStatus;

(...)

/**
 * @Mapping(method = "PUT", value = "rest/data")
 */
public updateData(dwHttpRequest &$request, dwHttpResponse &$response, dwModel &$model) {
    // do stuff here...
    return HttpStatus::OK;
}

```


## Return a view

A view is an HTML Smarty template.
See [https://www.smarty.net/](https://www.smarty.net/) for more information about Smarty.

```php
/**
 * @Mapping(method = "get", value = "welcome")
 */
public showWelcomePage(dwHttpRequest &$request, dwHttpResponse &$response, dwModel &$model) {
    return "view:./resources/welcome.html";
}

```
> In this case, use de $model object to add variables to the view.