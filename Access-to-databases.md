To connect to a db, you need to specify a connector into app web-inf/config.xml

## Add connector to config.xml

`<connectors>
	<connector name="db" type="dbi" dsn="mysqli://user:password@host:port/database" autoconnect="1" />
</connectors>`

* **name**: A custom name to access the connector into the code
* **type** : specify the database connector to use (need to be 'dbi')
* **dsn** : the string dsn to access the database (mysqli is used to access mysql databases)
* **autoconnect** : set "1" to auto initialize the connection to the database (recommanded). You can use "0" but in this case the connection need to be set manually

## Access to the database object

Then, you cann access to the database connection using

`use dw\dwFramework as dw;`

`$db = db::App() -> getConnector("db");`

## Use the table factory

`$doc = $db -> factory("documents");`

## Get a record

This will find record where 'id' value is '1'

`$doc -> id = "1"; $doc -> find();`

or

`$doc -> find(array("id" => "1"));`

## List records

`$doc -> find();`
`do { echo $doc -> id; } while($doc -> fetch());`
