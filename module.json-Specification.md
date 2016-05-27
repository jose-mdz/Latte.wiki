This file goes inside a `module` directory and contains metadata about the module.

|Field|Type|Description|
|---|---|---|
|connection|object|Database connection of module. See Connection.|
|version|string|Version of the module|
|module-include|array|Modules to include as a dependency|

#Connection
The connection parameter is used to specify a connection to a database. It may either include the parameters of the connection, or name a file where the connection parameters reside.

If parameters embedded:

|Parameter|Type|Description
|---|---|---
|database|string|Name of database
|host|string|Address of host
|password|string|Password to use
|user|string|User to use

Example:
```json
"connection": {
    "host": "127.0.0.1",
    "user": "root",
    "password" : "myPassword",
    "database": "myDatabase"
}
```

If file to connection specified:

|Parameter|Type|Description
|---|---|---
|file|string|Path of file (relative to module)

Example:
```json
"connection": {
    "file": "../../../connection.json",
}
```
The contents of the file `connection.json` should be a lone JSON object, for example:
```json
{
    "host": "127.0.0.1",
    "user": "root",
    "password" : "myPassword",
    "database": "myDatabase"
}
```
