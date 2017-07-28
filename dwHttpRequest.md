# dwHttpRequest

This object is implemented by the framework for each request received. It contains usefull methods to easily access to the request data and parameters.

## Methods

### getRequestBody()

Return the body content of a POST / DELETE request

### isJSONContent()

Check the contentType header to determine if the request contains JSON contents

### :star: Body()

Alias of _getRequestBody()._
If the contentType is JSON, convert the content into a json object.

### getUri()

Return the requested uri

### getMethod()

Return the HTTP Method of the current request (POST, GET, DELETE, etc...)

### getContentType()

Return the HTTP content type header value

### getRequestParam() 

Return a request url parameter.

### :star: Param() 

Alias of getRequestParam()

### getPostParam() 

Return a form parameter.

### getScheme()

Return the scheme value of the request url (default is 'http')

### getHost()

Return the host value of the request.
Equivalent of $_SERVER['REQUEST_SCHEME']

### getHost()

Return the host value of the request url.
Equivalent of $_SERVER['HTTP_HOST']

### getProtocol()

Return the protocol value of the request url.
Equivalent of $_SERVER['SERVER_PROTOCOL']

### getContext()

Return the context value of the request url.

### getRoot()

Return the root uri.

### :star: getBaseUri($uri)

Return an url

### getHeader()

Return a header value.

### :star: Header()

Alias of _getHeader()_.

### isHeaderExists($name)

Return true if a header exists into the request.

### getPathVar($name)

Return the value of a path parameter.

### :star: Path($name)

Alias of _getPathVar()_.
The value is decoded using urldecode() function.

### getUploadedFile($name)

Return the a file request object.

### :star: File($name)

Alis of _getUploadedFile()_.

See [dwRequestFile](dwRequestFile)