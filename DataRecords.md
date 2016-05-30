DataRecords are object representation of tables in your database. This records are ready to be transported between server and client, back and forth.

It saves you lots of time and error prone coding because you can easily manipulate your table records using object-oriented notation.

We assume that writing this bit of PHP code:
```php
$p = new Product();
$p->name = "TV";
$p->price = 1000;
$p->save();
```
Is way easier than typing the statement:
```sql
INSERT INTO TABLE 
product (name, value)
VALUES ('TV', 1000)
```
Although the amount of code is similar, but the one on Latte is managed, autocompleted and easier to remember.