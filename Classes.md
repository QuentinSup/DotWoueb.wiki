# Classes

## dwHttpRequest

### getRequestBody()

Return the body content of a POST / DELETE request

### isJSONContent()

Check the contentType header to determine if the request contains JSON contents

### Body()

Alias of getRequestBody().
If the contentType is JSON, convert the content into a json object.

### getRequestUri()

Return the requested uri