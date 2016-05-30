#Everything Data
`DataLatte` is the main PHP class where all data related action happens. This class is responsible for making SQL queries, managing the database connections, and retrieving records.

##`DL` Sugar
Although all the action happens in the `DataLatte` class, you may use the shorthand `DL`. It keeps your code cleaner and it's easier to type.

```php
// Retrieve the current date and time.
echo DataLatte::getSingle("SELECT NOW()");

// This line is exactly the same than the one above.
echo DL::getSingle("SELECT NOW()");
```

##Managing Connections
In regular Latte code you should not tamper with the data connection. It is **highly recommended** to use the `connection` setting in [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification).

Although, when needed, you should know the following:
- `DataLatte` operates on a `$current` connection.
- This connection is of type `DataConnection`.
- If you need an alternate connection to write or retrieve data from another connection, you may change this connection at runtime.
- You may also intialize the `$current` connection all by yourself before making any calls to `DataLatte`.

```php

// Catch the current connection
$connectionCache = DL::$current;

// Change DataLatte connection temporally
DL::$current = new DataConnection('user', 'pass', 'host', 'db');

// [Do some stuff]

// Restore the previous connection
DL::$current = $connectionCache;
```

#Submitting SQL

##DL::update()
##DL::getSingle()
##DL::getCache()
#Retrieving Records
##arrayOf
##oneOf
##pageOf
##Retrieving Records With Linked Objects
##The `#COLUMNS` Wildcard
#Date and Time Utils