#Everything Data
`DataLatte` is the main PHP class where all data related action happens. This class is responsible for making SQL queries, managing the database connections, and retrieving records.

##`DL` Sugar
Although all the action happens in the `DataLatte` class, you may use the shorthand `DL`. It keeps your code cleaner and it's easier to type.

##Managing Connections
In regular Latte code you should not tamper with the data connection. It is **highly recommended** to use the `connection` setting in [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification).

Although, when needed, you should know the following:
- `DataLatte` operates on a `$current` connection.
- This connection is of type `DataConnection`.
- If you need an alternate connection to write or retrieve data from another connection, you may change this connection at runtime.
- You may also intialize the `$current` connection all by yourself before making any calls to `DataLatte`.

#Submitting SQL
##Making Update Queries
##Getting Data
#Retrieving Records
##arrayOf
##oneOf
##pageOf
##Retrieving Records With Linked Objects
##The `#COLUMNS` Wildcard
#Date and Time Utils