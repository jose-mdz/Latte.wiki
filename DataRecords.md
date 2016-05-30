DataRecords are *object representation* of **tables in your database**. This records are ready to be transported between server and client, back and forth.

It saves you lots of time and error prone coding because you can easily manipulate your table records using object-oriented notation.

The examples on this page assume you have a table named **product** with the following specification:

**Table `product`**

|Field|Type|Extra
|---|---|---
|idproduct|int|auto_increment
|name|varchar(128)|
|tag|varchar(128)|
|price|float|

#Auto Incremental Values
In order to work, all tables you declare as records for Latte **must have an auto-increment** unique key.

At the moment latte will not throw a warning when an auto-increment key is not present in the table, but the behavior of the record will be erroneous. 

#Declaring Records in `module.json`
In order to have your records under the management of Latte, you should declare them in the [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification) file.

A typical declaration of records should look like:

```json
"records" : [
  "Product",
  "Purchase",
  "Stock"
]
```
This names should match the names on your database table, without casing. For example, on our database the table names in MySQL for this are: `product`, `purchase` and `stock`; All lowercase.

##Use the Name of Record You Want
Use the names you want the final records to have. Let's say there is another table that is named `producttag` in our database. The record can be named `RecordTag`, by specifying it on the declaration:
```json
"records" : [
  "Product",
  "ProductTag",
  "Purchase",
  "Stock"
]
```
This way, the record files will be named `ProductTag.php` and `ProductTag.ts`, and the names of the classes on both PHP and Typescript will be `ProductTag`. The name of the table in MySQL can keep its naming in all lowercase with no interfering functionality.

#Auto Generated Files
When you compile your module with a records declaration, `xlatte` will look for the names of the records and create files for them if they are not present.
- For **PHP**, files will be created on the `latte/module/php` folder.
- For **TypeScript**, files will be created on the `latte/module/ts/records` folder, because there is usually much more logic than the one of Records in the client side.

Both of the files contain an empty definition of a class named like the record, and both of them inherits from a base class which inherits from `DataRecord`. 

For example, the PHP file for the `Product` record should look like this:
```php
class Product extends productBase{

}
```
Here, `productBase` is also a class automatically created by Latte where additional information about the record is placed, like the fields it contains, the keys and the name of the auto-incremental field. It extends `DataRecord` which is the base class for all Latte Records.


#Records in PHP
The records in PHP are generated directly on the `latte/module/php` folder.

##`insert()`, `update()`, and `save()`

##`delete()`

##Saving Records
```php
$p = new Product();
$p->name = "TV";
$p->price = 1000;
$p->save();  // Inserts if not inserted, Updates otherwise.
```

##Deleting Records

##Packing