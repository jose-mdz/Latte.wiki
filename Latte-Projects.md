A latte project is delimited by the workspace of a website.

#Directory Structure of a Latte Project
The typical anatomy of a latte project looks like this:
```
📂 LatteProject/
   📁 latte/        Private side of project
   📁 html/         Public side of project
   📄 xlatte.json   Metadata about the project
```

#Private Side of Project
The private side of the project contains all the source code of your project. The`latte` folder may contain **only module** directories. A typical `latte/` folder would look like this:

```
📂 latte/
   📁 app/
   📁 latte/
   📁 latte.data/
   📁 latte.ui/
   📁 latte.data.ui/
   📁 latte.element/
```

Details about the content of these folders is specified in [Modules](https://github.com/menendezpoo/Latte/wiki/Modules)

#Public Side of Project
The public side of project contains all the files that are visible to the world, hence the `html` name of the folder. It's important to keep this directory clean to avoid having a mess of scripts.

A typical html folder of a Latte project would look like this:
```
📂 html/
   📁 latte/
   📄 index.php
```
⛔**Do not manipulate contents of `html/latte/`**. You usually shouldn't have a reason to mess around with this folder. The *xlatte* tool will handle the comes and goes of this folder and changing something in it may provoke in unpredictable behaviour.

#xlatte.json
The presence of this file is required for the *xlatte* tool and the contents should be as follow:
```json
{
  "modules": "latte/",
  "output": "html/latte/",
  "output-url": "latte"
}
```
Changing the values of this fields it's not yet well tested.