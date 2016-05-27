Latte is designed to work by modules. Modules are pieces of code that serve specific purposes, like DLLs on Windows, Jars on Java and libraries in general. Modules can be independent or may have dependencies on other modules.

#Directory structure of a Latte Project
The typical anatomy of a latte project looks like this:
- `LatteProject/`
  - `latte/` Private side of project
  - `html/`  Public side of project

##Private Side of Project
The private side of the project contains all the source code of your project. The`latte` folder may contain **only module** directories. The typical anatomy of a latte module directory looks like this:
- `module.name/`
  - `lang/`
  - `php/`
  - `support/`
  - `ts/`
  - `module.json`

### `lang` directory
This directory contains language strings files. Language strings are files with `txt` extension with the format:
- `stringKey String Value`

This is a string key followed by a blank space and then the contents of the string. The rules for naming stringKeys are the same that goes for variables on JavaScript, since they are represented as variables inside code. String contents may have an `%s` symbol to replace it by a value. For example:

Contents of `lang/en.txt`:
```
appName My App
helloS Hello %s!
```

When in TypeScript code, you may reference the string as:
```typescript
log(sprintf(strings.helloS, 'John'))
```
