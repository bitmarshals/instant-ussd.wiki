InstantUssd is a USSD development library meant to provide you with a set of tools to help you easily and quickly build your own USSD applications.

## Usage

### Initialization

Instantiate `Bitmarshals\InstantUssd\InstantUssd` passing in `instant_ussd` config and your controller instance.

```php
// Within your Controller
use Bitmarshals\InstantUssd\InstantUssd;

$instantUssdConfig = $config['instant_ussd'];
$instantUssd       = new InstantUssd($instantUssdConfig, $this);

```
### Ussd Service

Retrieve an instance of `Bitmarshals\InstantUssd\UssdService` from `InstantUssd`. This service provides utilities for parsing, packaging and handling incoming USSD data.

```php
$ussdParams  = $_POST;
$ussdText    = $ussdParams['text'];

// package incoming data in a format instant-ussd understands
$ussdService = $instantUssd->getUssdService($ussdText);
$ussdData    = $ussdService->packageUssdData($ussdParams);
```
## More

1. [Installation](https://github.com/davidbwire/instant-ussd/wiki/Installation)
1. [Configuration](https://github.com/davidbwire/instant-ussd/wiki/Configuration)
1. [Looping Menus](https://github.com/davidbwire/instant-ussd/wiki/Looping-Menus)
1. [Capturing Incoming Data](https://github.com/davidbwire/instant-ussd/wiki/Capturing-Incoming-Data)
1. [Sample Application](https://github.com/davidbwire/instant-ussd-app)


[Installation &rArr;](https://github.com/davidbwire/instant-ussd/wiki/Installation)