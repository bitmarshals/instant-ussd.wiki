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
### Navigation Checks

Before proceeding further we need to run a few test to check if we should exit early, show home page (very first screen in a USSD flow) or navigate to the previous screen.

#### Exit Check
```php
// Should we EXIT early?
$isExitRequest = $ussdService->isExitRequest();
if ($isExitRequest === true) {
    return $instantUssd->exitUssd([])
                    ->send();
}
```
#### Home Page Check

```php
// Should we SHOW HOME Page?
$isFirstRequest       = $ussdService->isFirstRequest();
$userRequestsHomePage = $ussdService->isExplicitHomepageRequest();
if ($isFirstRequest || $userRequestsHomePage) {
    // set your home page
    $yourHomePage = "home_instant_ussd";
    return $instantUssd->showHomePage($ussdData, $yourHomePage)
                    ->send();
}
```
#### Go Back Check
```php
// Should we GO BACK?
$isGoBackRequest = $ussdService->isGoBackRequest();
if ($isGoBackRequest === true) {
    $resultGoBak = $instantUssd->goBack($ussdData);
    if ($resultGoBak instanceof Response) {
        return $resultGoBak->send();
    }
    // fallback to home page if previous menu missing
    return $instantUssd->showHomePage($ussdData, 'home_*')
                    ->send();
}
```
 
## More

1. [Installation](https://github.com/davidbwire/instant-ussd/wiki/Installation)
1. [Configuration](https://github.com/davidbwire/instant-ussd/wiki/Configuration)
1. [Looping Menus](https://github.com/davidbwire/instant-ussd/wiki/Looping-Menus)
1. [Capturing Incoming Data](https://github.com/davidbwire/instant-ussd/wiki/Capturing-Incoming-Data)
1. [Sample Application](https://github.com/davidbwire/instant-ussd-app)


[Installation &rArr;](https://github.com/davidbwire/instant-ussd/wiki/Installation)