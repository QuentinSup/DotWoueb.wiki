# The Database Interface

Dbi, as "DataBase Interface", is designed to be a powerfull interface between the code implementation and any database.
It provides methods and functions to easily manipulate entries and prevent issues like SQL injection.

It is based on dynamic interface resolution of the remote database.

For example, this is a standard 'user' entity table from MySQL definition : 
```sql
CREATE TABLE `user` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `firstName` varchar(150) COLLATE utf8_unicode_ci DEFAULT NULL,
  `lastName` varchar(150) COLLATE utf8_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
)
```

The dbi processor will extract the definition of the table to create a dynamic PHP class definition of this entity, for a clever interpretation of the data set.

For example : 
```php
$doc = $db -> factory('user');
$doc -> id = 1;
$doc -> firstName = 'Johnny';
$doc -> update();
```
In this case, the dbi processor will detect that 'id' is the primary key of the entity 'user'. So it will use the value set as a WHERE statement.
```sql
UPDATE 'user' SET firstName = 'Johnny' WHERE id = '1';
```
