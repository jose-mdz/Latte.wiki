Now that you know the basics of how Latte Works, you may get your hands to work:

#Where to Start?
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

