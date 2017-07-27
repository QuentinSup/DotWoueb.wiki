# The controllers

The framework use controllers to define what to do.

By convention, the controllers need to be located under the '`controllers`' directory, under your app folder.

### Create a new controller

Create a new php file under the controllers directory (eg. : mycontroller.php), and create a new php class wich extends the `dw\classes\controllers\dwBasicController`.

```php
<?php

use dw\classes\controllers\dwBasicController;
use dw\classes\dwHttpRequest;
use dw\classes\dwHttpResponse;
use dw\classes\dwModel;

class mycontroller extends dwBasicController {

    public function main(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {}

}

?>
```

That's all ! The controller will be automatically be loaded by the framework.

> Please notice that the name of the class **must** be strictly identical to the name of the php file (eg. : mycontroller.php > class mycontroller).

***

**More**
+ See [Mapping annotation](Mapping-annotation)