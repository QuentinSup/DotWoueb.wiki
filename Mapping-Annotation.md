# @Mapping annotation

The dotWoueb framework use an annotation '@Mapping' to match the request and the method to execute.

```php
@Mapping(value = '/', method = "GET", consumes = "", produces = "")
```

* **value** : the path (required) ('/' mean the root of the website)
* **method** : the method filter (optional). Could be a valid http method GET, POST, DELETE, PUT. When set, the function is resolved only if the request method match to the value.
* **consumes** : the contentType filter (optional). As the method, the function is resolved only if the request contentType match to the value.
* **produces** : the contentType of the response. If set, the content-type header of the response will be automatically set to the value.

```php
class mycontroller extends dwBasicController {

    /**
     * @Mapping(value = '/')
     */
    public function main(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
        return "hello world !";   
    }

}
```

> Use `http://yoururl.com/` to show 'hello world !'

It is also possible to combine the @Mapping annotation of the method with the global class annotations.

```php
/**
 * @Mapping(value = '/goto')
 */
class mycontroller extends dwBasicController {

    /**
     * @Mapping(value = '/main')
     */
    public function main(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
        return "hello world !";
    }

}
```

> Use `http://yoururl.com/goto/main` to show 'hello world !'

Multi @Mapping is also supported

```php
/**
 * @Mapping(value = '/goto')
 */
class mycontroller extends dwBasicController {

    /**
     * @Mapping(value = '/main')
     * @Mapping(value = '/main2')
     */
    public function main(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
        return "hello world !";
    }

}
```

> Use `http://yoururl.com/goto/main` 
> or `http://yoururl.com/goto/main2` to show 'hello world !'