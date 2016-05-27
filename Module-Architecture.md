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
This directory contains [Language Files](https://github.com/menendezpoo/Latte/wiki/Language-Files). Keep in mind that **even if you are publishing your app in only one language** it's always recommended to use this way of coding because it makes the code cleaner and more maintainable.

### `php` directory
This is the directory where your PHP classes should be. One class per file, named equal because of *autoloading*.

### `ts` directory
This directory contains all your TypeScript source code classes. Although we suggest as a (best practice)[https://github.com/menendezpoo/Latte/wiki/Best-Practices] to use one class per file, all the `.ts` files are concatenated before compiling.
