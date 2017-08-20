To install this package you will need:

- PHP 5.6+

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"repositories": [
        {
            "type": "vcs",
            "url": "ssh://git@bitbucket.org/davidbwire/instant-ussd.git"
        }
    ],
"require": {
    "bitmarshals/instant-ussd": "dev-master"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require bitmarshals/instant-ussd:dev-master
```
Once the package is installed the next step is dependant on which framework you're using. We recommend following [InstantUssd App](https://github.com/davidbwire/instant-ussd-app) file structure.

[&lArr; HOME](https://github.com/davidbwire/instant-ussd/wiki) | [CONFIGURATION &rArr;](https://github.com/davidbwire/instant-ussd/wiki/Configuration)
