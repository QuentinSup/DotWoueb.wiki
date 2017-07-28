# dwRequestFile

This object is used to manipulate uploaded file request.

## Quick use

### Using request accessor
```php
$requestFile = request::getRequestFile('file');
```

### From controller
```php
/**
 * @Mapping(value = 'form', method = "post")
 */
public function form(dwHttpRequest $request, dwHttpResponse $response, dwModel $model) {
   $requestFile  = $request -> File('file');
}
```


### By hand
```php
use dw\classes\dwRequestFile;

$requestFile = new dwRequestFile();
$requestFile -> fromArray($_FILES['file']);
```

or 

```php
use dw\classes\dwRequestFile;

$requestFile = dwRequestFile::factory('file');
```

## Static methods

### :star: static factory(name)

Create and initialize an dwRequestFile object from the $_FILES global var.

+ name : the file parameter name into the request.

### static hasUpload()

Return true is $_FILES contains data.

### static countUpload()

Count elements from $_FILES global var.

## Methods

### :star: is_uploaded()

Return true to check the file has been uploaded by HTTP POST.

### getSize()

Return the size of the uploaded file.

### getName()

Return the name of the uploaded file.

### :star: save(location = ".", name = null)

Save the temporary uploaded file to a permanent location.

+ location : the new location
+ name: the new name (if set. if not use the name of the file)