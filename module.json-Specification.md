This file goes inside a `module` directory and contains metadata about the module.

|Field|Type|Description
|---|---|---
|after-make|array|Array of file paths to execute after making the module release (relative to the module)
|before-make|array|Array of file paths to execute before making the module release (relative to the module)
|connection|object|Database connection of module. See Connection.
|module-include|array|Modules to include as a dependency
|php-include|array|Array of names of php classes you want to include on PHP code.
|release-export|array|Array of file paths to export along with compiled code (relative to `support/`)
|records|array|Array of names of database tables you want to use as records in the module.
|ts-include|array|Array of files paths to include as reference when compiling TypeScript (relative to `support/`)
|ua-include-css|array|Array of CSS file paths to include along with module code.(relative to `support/`)
|ua-include-js|array|Array of JavaScript file paths to include along with module code.(relative to `support/`)
|version|string|Version of the module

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