#Everything Data
`DataLatte` is the main PHP class where all data related action happens. This class is responsible for making SQL queries, managing the database connections, and retrieving records. 

All the methods and properties in the `DataLatte` class are `static` and so you should **never instantiate** this class.

The examples on this page assume you have a table named **product** with the following specification:

**Table `product`**

|Field|Type|Extra
|---|---|---
|idproduct|int|auto_increment
|name|varchar(128)|
|tag|varchar(128)|
|price|float|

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

##`oneOf()`
This method returns a record as a result from the submitted query. It takes two arguments:
-  `className`. Name of the class of the record you want as a result.
- `query`. Actual SQL to retrieve data about the record.

If the query returned no result, the returned value will be `null`.
```php
// Retrieve product 1981
$product = DL::oneOf('Product', "
  SELECT *
  FROM product
  WHERE idproduct = 1981
");

// Change price
$product->price *= 0.1;

// Save changes
$product->save();
```

##`arrayOf()`
This method works just like `oneOf`, but returning an array of the specified record.

If the query returned no result, an **empty array** will be returned.
```php
// Retrieve red products
$products = DL::arrayOf('Product', "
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

##`pageOf()`
This is a little more sophisticated method that helps to get paginated data. You submit a regular select statement and `DataLatte` will modify a little about your query to make it paginated. 
You should pass the following arguments:
- `className`. Name of the class of records you want to retrieve.
- `query`. SQL statement for retrieving

The result of calling this method is an array containing the following data:
- `records`. Actual array of records of current page.
- `recordcount`. Count of records in listing
- `page`. Page index of this result (First page is 1).
- `pages`. Total of pages in this result.

For example, lets assume that the product list is way to large to retrieve in only one query to the database. It's a bad idea to ask for all products since server memory may become short:
```php
// Asking for all products is inefficient
$products = DL::arrayOf('Product', "SELECT * FROM product");
```
You should better ask for a segment of products:
```php

// Asking for the first page  (50 products per page)
$products = DL::pageOf('Product', "SELECT * FROM product", 1, 50);

// Asking for the second page (30 products per page)
$products = DL::pageOf('Product', "SELECT * FROM product", 2, 30);

```

**How `DataLatte` does it?**

It inserts the `SQL_CALC_FOUND_ROWS` flag after the `SELECT` keyword, it also appends `LIMIT` and `OFFSET` statements at the end to delimit which rows to retrieve.

##Retrieving Records With Linked Objects
All the record retrieving methods above have the ability to return child objects of the record.

For example, lets assume that additional to the product table, you have the following tables:

**Table `stock`**

|Field|Type|Extra
|---|---|---
|idstock|int|auto_increment
|idproduct|int|
|qty|float|


**Table `purchase`**

|Field|Type|Extra
|---|---|---
|idpurchase|int|auto_increment
|idproduct|int|
|qty|float|

You may retrieve the product with the attached object of `stock`:
```php
// Get product with *stock* entry
$product = DL::oneOf('Product, Stock', "
  SELECT *
  FROM product
    INNER JOIN stock USING (idproduct)
  WHERE idproduct = 1981
");

// Echo the amount of stock
echo $product->stock->qty;
```
Or you may retrieve the product with the attached values of `stock` and `purchase`:
```php
// Get product with *stock* and *purchase* entry
$product = DL::oneOf('Product, Stock, Purchase', "
  SELECT *
  FROM product
    INNER JOIN stock USING (idproduct)
    INNER JOIN purchase USING (idproduct)
  WHERE idproduct = 1981
");

// Now product has two properties: stock and purchase
echo $product->stock->qty;
echo $product->purchase->qty;

```
In the examples above, Latte decided the name for the properties of attached objects, by converting the record name to the name of the table the record represents. 

You can **specify the name of the variable** on the object by specifying the name after the record name. This also implies the table mention in SQL should have the **same name** of the alias implied:

```php
// Get product with *stock* entry
$product = DL::oneOf('Product, Stock s', "
  SELECT *
  FROM product
    INNER JOIN stock as 's' USING (idproduct)
  WHERE idproduct = 1981
");

// Echo the amount of stock
echo $product->s->qty;
```

##The `#COLUMNS` Wildcard
When retrieving information from multiple tables, values can get crossed. Specifying value by value may be a hard task, that's why `DataLatte` will recognize the `#COLUMNS` wildcard inside your SQL query to replace it for a value by value select.

For example:
```php
/*
 Since both of the tables *stock* and *purchase* have a field named *qty*, 
 the value will be crossed. Using #COLUMNS will solve this issue.
 */
$product = DL::oneOf('Product, Stock, Purchase', "
  SELECT #COLUMNS
  FROM product
    INNER JOIN stock USING (idproduct)
    INNER JOIN purchase USING (idproduct)
  WHERE idproduct = 1981
");
```
Before the SQL statement is submitted to the database, the `#COLUMNS` wildcard will be 
replaced for the field by field listing, so the query:
```sql
SELECT #COLUMNS
FROM product
  INNER JOIN stock USING (idproduct)
  INNER JOIN purchase USING (idproduct)
WHERE idproduct = 1981
```
Will be expanded to:
```sql
SELECT 
  product.idproduct AS 'product.idproduct',
  product.name AS 'product.name',
  product.tag AS 'product.tag',
  product.price AS 'product.price',
  stock.idstock AS 'stock.idstock',
  stock.idproduct AS 'stock.idproduct',
  stock.qty AS 'stock.qty',
  purchase.idpurchase AS 'purchase.idpurchase',
  purchase.idproduct AS 'purchase.idproduct',
  purchase.qty AS 'purchase.qty'
FROM product
  INNER JOIN stock USING (idproduct)
  INNER JOIN purchase USING (idproduct)
WHERE idproduct = 1981
```
The field recognition system on `DataLatte` will accurately match each field value with the property on the object where it belongs.

#Date and Time Utils
`DataLatte` includes a copule of methods for easier handling of MySQL style date and time format.
##`date()` and `dateTime()`
Converts a PHP timestamp into a MySQL formatted date or date and time. When **no argument** is passed to this method, the current timestamp will be used.
```php

// Gets date
echo DL::date(); // Prints 2016-05-30

// Get date and time
echo DL::dateTime(); // Prints 2016-05-30 11:47:00

// Tomorrow
echo DL::date(time() + 24 * 60 * 60); // Prints 2016-05-31

```
##`timestamp()`
This function does the opposite by taking the MySQL formatted date and time and returning it as a PHP Unix timestamp.

```php

// Date
echo DL::timestamp('2016-05-30'); // Prints 1464584400

// Date and time
echo DL::timestamp('2016-05-30 11:47:00'); // Prints 1464626820


```
