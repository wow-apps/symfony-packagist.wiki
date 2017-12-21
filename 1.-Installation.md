# Installation:

## Requires:

* PHP 7.0+
* Symfony 3.0+
* Guzzle Client 6.0+

## Step 1: Download the Bundle

```json
"require": {
        "wow-apps/symfony-packagist": "^1"
}
```

or

```bash
$ composer require wow-apps/symfony-packagist 
```

## Step 2: Enable the Bundle (skip for Symfony 4)

```php
// ./app/AppKernel.php

public function registerBundles()
{
    $bundles = array(
        // ...
        new WowApps\PackagistBundle\WowAppsPackagistBundle(),
    );

    // ...

    return $bundles
}
```