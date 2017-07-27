Here is a standard structure of a project : 

_ /dw
__ /www
___ /<project>
____ /controllers
---- /web-inf
----- web.xml
---- /webapp
---- index.php
---- .htaccess
--- dw.php
--- dw.xml
--- log4php.xml



+ dw directory : contains DotWoueb framework resources
    + www directory : contains projects directories
        + dw.php : DotWoueb main file
        + dw.xml : DotWoueb configuration file
        + log4php.xml : DotWoueb log configuration file
        + <project> directory : contains a project resources
                 + index.php : project main file (target url to this file for each project)
                 + .htaccess : apache configuration file. Contains url rewriting
                 + controllers directory : contains PHP controllers
                 + web-inf directory : contains project configuration files
                                 + web.xml : Project configuration file
                 + webapp directory : put all projects resources (html, css, js, etc...) into this directory.



