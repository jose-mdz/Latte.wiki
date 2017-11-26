This file goes inside a `module` directory and contains metadata about the module.

|Field|Type|Description
|---|---|---
|after-make|array|Executes a script after compiling
|before-make|array|Executes a script before compiling
|connection|object|Database connection of module
|module-include|array|Modules to include as a dependency
|php-include|array|Globally includes PHP files in code
|release-export|array|Exports files to release folder
|records|array|Specifies records to use in module
|ts-include|array|TypeScript references for compiling
|ua-include-css|array|CSS files to include app
|ua-include-js|array|JavaScript files to include in app
|ua-main|string|Specifies the TypeScript Main class
|version|string|Version of the module

# Details About Fields

## `after-make` and `before-make`
Array of file paths to execute after making the module release (relative to the module)

## `connection`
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

## `module-include`
Modules to include as a dependency

## `php-include`
Array of names of php classes you want to include on PHP code.

## `release-export`
Array of file paths to export along with compiled code (relative to support/)

## `records`
Array of names of database tables you want to use as records in the module.

## `ts-include`
Array of files paths to include as reference when compiling TypeScript (relative to support/)

## `ua-include-css`
Array of CSS file paths to include along with module code.(relative to support/)

## `ua-include-js`
Array of JavaScript file paths to include along with module code.(relative to support/)

## `ua-main`
Specifies the Main class at TypeScript level. The default value for this field is `latte.Main`

## `version`
Version of the module

