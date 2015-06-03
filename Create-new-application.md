The framework is **multi apps**.

By convention, the apps need to be located into the folder "/www".

## Create a new app

#### Create folder

Create a folder with the name of your app into the 'www' directory. 

`Eg: www/myapp`

#### Create configuration file

Create a folder '`web-inf`' under your app (eg. : www/myapp/web-inf), and create an xml file named '`config.xml`'

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<application>
    <about>
        <name>MyApp</name>
        <author>Your name</author>
        <version>The version</version>
        <description></description>
    </about>
    <config>
        <application />
    </config>
</application>
```

#### Create .htaccess

Create an '`.htaccess`' file under the app dir and copy / paste the following code :
```xml
<Files config.xml>
<LIMIT GET POST>
Deny From All
</LIMIT>
</Files>
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^.*$ - [NC,L]
RewriteRule ^.*$ index.php [NC,L]
```

### Create loader file

Create a file named '`index.php`' under the app dir and copy / paste the following code :

```php
<?php

include_once('../dw.php');

use dw\dwFramework as dw;

dw::App() -> dispatch();

?>
```

Please notice that the target of your url domain should be your app repository (so 'http://url.com/' should target to /www/myapp/)