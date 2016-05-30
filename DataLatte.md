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
`DataLatte` is designed for you to have SQL freedom around your coding. *Beware* of potential security risks and use this responsibly in your code.

##`update()`
Makes a typical update query to the database.

```php
// Increase prices of products red by 10%
DL::update("
  UPDATE product
  SET price = price * 0.1
");
```

##`getSingle()`
This statement is useful for getting the result of a **one value** statement. It doesn't matter if the query returns more rows or columns, this will always return the first value of the first row of the result.
```php
// Retrieve the current date and time
$dateTime = DL::update("SELECT NOW()");
```
##`getCache()`
This query catches all data in an array structure.
```php
// Retrieve red products
$data = DL::update("
  SELECT *
  FROM product 
  WHERE tag = 'red'
");

// $data is an array with product values

```
##`getReader()`
This method returns a `DataReader` object instead of an array. This means that keeps the connection open and waits for you to read the result from the database. Use this method for retrieving **large amounts of data**.
```php
// Retrieve all the products catalog and write it to a file
$reader = DL::getReader("SELECT * FROM product");

// Write contents to a file
while($r = $reader->read()){
   file_put_contents("products.txt", $r, FILE_APPEND);
}
```

#Retrieving Records
One of the **main advantages** of the data layer is the ability to retrieve records directly from making SQL queries.

In order for this methods to work, you should have declared what records you are using in your [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification) file.

##`oneOf`
This method returns a record as a result from the submitted query. It takes two arguments:
-  `className`. Name of the class of the record you want as a result.
- `query`. Actual SQL to retrieve data about the record.

If the query returned no result, the returned value will be `null`.
```php
// Retrieve product 1981
$product = DL::oneOf('Product', "
  SELECT *
  FROM product
  WHERE id = 1981
");

// Change price
$product->price *= 0.1;

// Save changes
$product->save();
```

##`arrayOf`
This method works just like `oneOf`, but returning an array of the specified record.

If the query returned no result, an **empty array** will be returned.
```php
// Retrieve red products
$products = DL::oneOf('Product', "
  SELECT *
  FROM product
  WHERE tag = 'red'
");

// Scan products
foreach($products as $product){

  // Change price
  $product->price *= 0.1;

  // Save changes
  $product->save();

}

```

##`pageOf`
##Retrieving Records With Linked Objects
##The `#COLUMNS` Wildcard
#Date and Time Utils