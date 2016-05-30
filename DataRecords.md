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

Use the names you want the final records to have.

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