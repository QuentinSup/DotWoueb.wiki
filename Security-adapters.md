The security adapters could be used to control the grant access of a request.

# Quick use

## Add BASIC Authorization

### Register the BASIC security adapter into configuration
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

> The 'class' attribute is used to load the adapter PHP class.

### Add annotation to a method of a controller

The BASIC Authorization access could be activated using the @Security annotation.

```php
<?php
/**
 * @Mapping(method = 'get', value = 'admin')
 * @Security(value = 'basic')
 */
public function adminPage(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
    // ...
}

?>
```
> When access to '/admin', a BASIC dialog will be shown to the user. And only the user/password defined into the configuration file will be granted (here : 'john/admin')

# Make your own

## Create a new security adapter class 

The PHP class need to inherit _dwSecurityAdapterInterfaceinterface_.
Put the new file into the following directory of the framework 'adapters/security/'.

For example : 'adapters/security/JhonDoeAuthorization.php';

```php
<?php 

namespace dw\adapters\security;

use dw\classes\dwSecurityAdapterInterface;
use dw\classes\dwHttpRequest;
use dw\classes\dwHttpResponse;

class JohnDoeAuthorization implements dwSecurityAdapterInterface {

    public function digestConfig($xml) {}

    public function prepare() {}

   /**
    * Authorize only request with a custom header value equals to "JohnDoe"
    */
    public function control(dwHttpRequest $request, dwHttpResponse $response) {
        $headerValue = $request -> Header('MySecurityHeader');
        return $headerValue && ($headerValue == 'JohnDoe');
    }
}
?>
```
> The class name need to match with the name of the file. Here : 'JohnDoeAuthorization'

## Register the security adapter into configuration
```xml
<config>
    <security>
        <adapters>
            <adapter name="JhonDoeAdapter" class="dw\adapters\security\JhonDoeAuthorization">
                <!-- no custom configuration is needed -->
            </adapter>
        </adapters>
    </security>
</config>
```
> The 'class' attribute is used to load the adapter PHP class : if you change or locate the PHP file in another directory, you have to deal with it.

### Add annotation to a method of a controller
```php
<?php
/**
 * @Mapping(method = 'get', value = 'admin')
 * @Security(value = 'JohnDoeAdapter')
 */
public function adminPage(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
    // ...
}

?>
```
> Notice that you can had multiple @Security annotations for a request. In this case, all the security controls need to be OK.

# The dwSecurityAdapterInterface interface

### digestConfig(xml)

This method is called when the framework is loading the adapter. The xml argument contains the XML adapter Tag of the configuration file.

### prepare()

This method is called when the framework is preparing objects for a request.

### control(dwHttpRequest, dwHttpResponse)

This function is called by the framework to control the access of a request.
Return false will stop the treatment and return a FORBIDDEN status to the request.