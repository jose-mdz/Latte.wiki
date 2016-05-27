Latte is designed to work by **modules**. Modules are pieces of code that serve specific purposes, like DLLs on Windows, Jars on Java and libraries in general. Modules can be independent or may have dependencies on other modules.

The **name** of the module is given by the folder containing the module. By default, when you download Latte, a module named `app` is already created. You may create as many modules as you want.

#You Compile Modules
By using the [xlatte](https://github.com/menendezpoo/xlatte) tool, you compile modules. Compilation should be done with the project directory as the current working directory.

For example, in the [Hello World](https://github.com/menendezpoo/Latte/wiki/Hello-World) project, you compiled the `app` module when you typed:
```
$ cd /path/HelloWorld
$ xlatte app
```

- You pass the name of the module as an argument to *xlatte*.
- No output will be thrown if a compiling succeeds.

#Directory Structure of a Latte Project
The typical anatomy of a latte project looks like this:
```
📂 LatteProject/
   📁 latte/        Private side of project
   📁 html/         Public side of project
   📄 xlatte.json   Metadata about the project
```

##Private Side of Project
The private side of the project contains all the source code of your project. The`latte` folder may contain **only module** directories. The typical anatomy of a latte module directory looks like this:
```
📂 module/
   📁 lang/
   📁 php/
   📁 support/
   📁 ts/
   📄 module.json
```

|Directory|Description
|---|---
|lang|Contains [Language Files](https://github.com/menendezpoo/Latte/wiki/Language-Files)
|php|Contains PHP Classes
|support|Contains mixed files like images or resources
|ts|Contains TypeScript classes
|[`module.json`](https://github.com/menendezpoo/Latte/wiki/module.json-Specification)|Metadata about module

###Notes
**lang/**. Keep in mind that **even if you are publishing your app in only one language** it's always recommended to use this way of coding because it makes the code cleaner and more maintainable.
**php/** One class per file, named equal because of *autoloading*.
**ts/** One class per file, named equal because of *autoloading*.


##Public Side of Project
The public side of project contains all the files that are visible to the world, hence the `html` name of the folder. It's important to keep this directory clean to avoid having a mess of scripts.

A typical html folder of a Latte project would look like this:
```
📂 html/
   📁 latte/
   📄 index.php
```
You usually shouldn't have a reason to mess around with the `html/latte` folder. The *xlatte* tool will handle the comes and goes of this folder.

##Releases Of Modules
The 📁`latte/` folder contains the compiled JavaScript and CSS files that modules need in order to run, along with other exports declared on [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification).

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
## xlatte.json
The presence of this file is required for the *xlatte* tool and the contents should be as follow:
```json
{
  "modules": "latte/",
  "output": "html/latte/",
  "output-url": "latte"
}
```
Changing the values of this fields it's not yet well tested.

