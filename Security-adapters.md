The security adapters could be used to control the grand accesses of a request.

# Quick use

## BASIC Authorization

The BASIC Authorization access could be activated using the @Security annotation.

### Add annotation to a method of a controller
```php
<?php
/**
 * @Mapping(method = 'get', value = 'admin')
 * @Security(value = 'basic')
 */
public function processRequest(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
    return true; // false will interrupt the treatment of the request
}

?>
```

## Register the BASIC security adapter into configuration
```xml
<config>
    <security>
        <adapters>
            <adapter name="Basic" class="dw\adapters\security\dwBasicAuthorization">
                <config>
                    <users>
                        <user name="john">admin</user>
                    </users>
                </config>
            </adapter>
        </adapters>
    </security>
</config>
```
> The framework take account of the order of the adapters into the configuration file.



# The dwSecurityAdapterInterfaceinterface

## init()

This function is called when the interceptor is loaded by the framework.

## prepareRequest(dwHttpRequest, dwHttpResponse, dwModel) 

This function is called before the treatment of a request.
+ Return **true** or nothing will continue the treatment.
+ Return **false** will stop the treatment.

> If an interceptor return false, the following interceptors **will** continue to be called but the treatment of the request will be stopped.

## processRequest(dwHttpRequest, dwHttpResponse, dwModel) 

This function is called just before the main treatment of a request by the controller.

+ Return **true** or nothing will continue the treatment.
+ Return **false** will interrupt immediately the treatment.

> If an interceptor return false, the following interceptors **will not** continue to be called and the treatment of the request will be stopped.

## terminateRequest(dwHttpRequest, dwHttpResponse, dwModel) 

This function is called after the treatment of a request.

> As _prepareRequest()_, this function is always called for each interceptors.