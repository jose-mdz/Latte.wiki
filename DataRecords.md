DataRecords are object representation of tables in your database. This records are ready to be transported between server and client, back and forth.

It saves you lots of time and error prone coding because you can easily manipulate your table records using object-oriented notation.

Being a little dramatic, but considering how much of code out there goes, the typical example of how to insert a record in the table product whould look like:
```php
$servername = "localhost";
$username = "username";
$password = "password";

// Create connection
$conn = mysqli_connect($servername, $username, $password);

// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Connected successfully

// Submit query
if(mysqli_query($conn, "INSERT INTO TABLE product (name, value) VALUES ('TV', 1000)")){
  echo "Inserted";
}else {
  die("Error executing query");
}

// Close connection
mysqli_close($conn);
```
The same thing would take much less, more readable lines of Latte code:
```php
$p = new Product();
$p->name = "TV";
$p->price = 1000;
$p->save();
```
Of course most of the work on the previous example is taken care of by Latte. Remember to set up your connection parameters in your module's [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification) file.