Now that you know the basics of how Latte Works, you may get your hands to work:

#Where to Start?

##Server Starts at `index.php`
The best place to start may be the `index.php` file. The default contents of this files are something like this:

```php
<?php

/**
 * It takes 3 lines to launch your app
 */

/// Include DataLatte
include 'latte/latte.php';

// Load App
LatteModule::loadMain('app');

/// Create document
$doc = new LatteDocument();
```

Line by line:

**Include DataLatte**
- This include should be on all your PHP scripts living outside a [Module](https://github.com/menendezpoo/Latte/wiki/Modules). This script initializes Latte itself.

**Load App**
- This line uses the `loadMain` method of the [LatteModule](https://github.com/menendezpoo/Latte/wiki/LatteModule) class. This method actually loads the module (and its dependencies) and sets it as the start point of loading for your code.

**Create the Document**
- This line creates a [LatteDocument](https://github.com/menendezpoo/Latte/wiki/LatteDocument) object. This object is in charge of rendering HTML content to the output. The reason you don't see any indication of output rendering is because by default, this class echoes the HTML content when destroyed in memory (at the very end of the script).

##Client Starts at `Main.ts`
The default contents of this file should look like this:
```typescript
module latte {

    /**
     * Main Class
     * Your app starts here.
     */
    export class Main {

        /**
         * Start your program on the constructor.
         */
        constructor() {
            log("Hello")
        }

    }

}
```
You might think this doesn't do much... and you might be just right. 

The `app` module is a pre-built module for you to jumpstart coding as soon as possible. When you set up your project, if you see a blank page, turn on your console and see the `Hello` message, you will know that the project is ready to start further development.

##Start Adding Classes
The best way to write code for your app is to create additional classes to complete your app. 

- Create PHP classes on the `📁latte/app/php` directory.
- Create TypeScript classes on the `📁latte/app/ts` directory.
- Compile the module by using
```
$ cd /path/MyProject
$ xlatte app
```
The initial `module-include` statement in the `module.json` refers only to the `latte` module. This will not get you very far.

#Time to Get Serious
We strongly recommend following the `latte.data`, `latte.ui` and `latte.element` Hello World tutorials:
- [Hello Data](https://github.com/menendezpoo/Latte/wiki/Hello-Data). Because almost every project you will do requires a database.
- [Hello UI](https://github.com/menendezpoo/Latte/wiki/Hello-UI). Recommended for Backends.
- [Hello Element](https://github.com/menendezpoo/Latte/wiki/Hello-Element). Recommended for Frontends.

