#About Code

##`boolean` Read-only properties
When creating a boolean read-only property, use a `is` prefix, e.g.:
```typescript
get isValid(): boolean{
  return true;
}
```

##Record Design
- Avoid placing server-going logic in regular properties or methods. Deliver all server functionality through the `@remote` methods

#About Projects

##One Class Per File
- ts/ folder: One class per file. Not following this guideline should lead to errors in compiling because of reference between classes.


##Avoid Messy Project Workspaces
Let's say you have an awesome-script.php file that handles a very specific task on your project.

Don't do this:
```
📂 html/
   📁 latte/
   📄 awesome-script.php
   📄 index.php
```

Because you'll end up with this:
```
📂 html/
   📁 latte/
   📄 awesome-script.php
   📄 another-super-most-awesome-script.php
   📄 handle-something.php
   📄 index.php
   📄 other-business-stuff.php
   📄 test-1.php
   📄 test-2.php
```

This kind of workspaces are difficult to maintain. Instead, make use of the `release-export` field of the [module.json](https://github.com/menendezpoo/Latte/wiki/module.json-Specification) file, and place it under your module code, like this:

```
📂 html/
   📁 latte/releases/my-module/support/actions/📄awesome-script.php
   📄 index.php
```

This way, your project looks still like this:
```
📂 html/
   📁 latte/
   📄 index.php
```

Only place scripts that are of true global usage, like this:
```
📂 html/
   📁 latte/
   📄 index.php
   📄 logout.php
   📄 login.php
   📄 main.php
```
This way your project will be less cluttered and more maintainable.