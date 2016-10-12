Latte is designed to work by **modules**. Modules are pieces of code that serve specific purposes, like DLLs on Windows, Jars on Java and libraries in general. Modules can be independent or may have dependencies on other modules.

#Modules are Directories
The **name** of the module is given by the directory of the module. By default, when you download Latte, a module named `app` is already created. You may create as many modules as you want.

##Naming Convention
Although you may name the module anyway you want, we recommend a `vendor.utility` format for the names of modules. For example, core modules of latte are called:

- `latte`
- `latte.data`
- `latte.ui`
- `latte.data.ui`
- `latte.element`

You may add your own modules as:

- `contoso.common`
- `contoso.main`

#You Compile Modules
By using the [xlatte](https://github.com/menendezpoo/xlatte) tool, you compile modules. Compilation should be done with the project directory as the current working directory.

For example, in the [Hello World](https://github.com/menendezpoo/Latte/wiki/Hello-World) project, you compiled the `app` module when you typed:
```
$ cd /path/HelloWorld
$ xlatte app
```

- You pass the name of the module as an argument to *xlatte*.
- No output will be thrown if a compiling succeeds.

#Anatomy of a Module
The typical anatomy of a latte module directory looks like this:
```
📂 module/
   📁 lang/
   📁 php/
   📁 support/
   📁 ts/
   📁 view/
   📄 module.json
```

|Directory|Description
|---|---
|`lang/`|Contains [Language Files](https://github.com/menendezpoo/Latte/wiki/Language-Files)
|`php/`|Contains PHP Classes
|`support/`|Contains mixed files like images or resources
|`ts/`|Contains TypeScript classes
|[`module.json`](https://github.com/menendezpoo/Latte/wiki/module.json-Specification)|Metadata about module
|`view`|Contains Views (HTML and CSS files)

>**Notes**
>
> - **lang/**. Keep in mind that **even if you are publishing your app in only one language** it keeps the code cleaner and more maintainable.
> - **php/** One class per file, named equal because of *autoloading*.
> - **ts/** One class per file, named equal because of *autoloading*.


#Releases Of Modules
The 📁`html/latte/releases` folder contains the compiled JavaScript and CSS files that modules need in order to run, along with other exports declared on [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification#release-export).

For example, the release of the `latte.ui` module is in the directory:
```
📂 html/
   📂 latte/
     📂 releases/
        📂 latte.ui/
           📄 latte.ui.js
           📄 en.js
           📄 es.js
   
```
#Handling Module Load
You can place a file named `_onLoad.php` on the `latte/module/php` directory.

This file can have any initialization you need to perform in your module, like for example:

- Constant declaration
- Includes of third party components
- [Security](https://github.com/menendezpoo/Latte/wiki/Data-Security) Initialization

#TypeScript Single Namespace
All the code in TypeScript is recommended to be programmed under the namespace `latte`. This allows you to reference your code without mentioning the module where its placed, but also gives you the responsibility to program choosing very carefully the names of your classes.

To make a class part of the `latte` module declare it like the following example:
```typescript
/*
 * Declare latte module
 */
module latte {

    export class MyClass {

    }

}
```

 