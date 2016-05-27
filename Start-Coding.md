Now that you know the basics of how Latte Works, you may get your hands to work:

#Where to Start?
Well the best place to start may be the `index.php` file. The default contents of this files are something like this:

```php
<?php

/**
 * It takes 3 lines to launch your app
 */

/// Include DataLatte
include 'latte/latte.php';

// Load app
LatteModule::loadMain('app');

/// Create document
$doc = new LatteDocument();
```