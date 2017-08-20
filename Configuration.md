InstantUssd configuration should all be accessible from `instant_ussd` key.

## Top Level Keys

```php
/* iussd.config.php */

use Bitmarshals\InstantUssd;

return [
    "instant_ussd" => [
        'db' => [
        // database config options
        ],
        'ussd_menus' => [
        // ussd menu config options
        ],

        // Pointer to UssdEventManager that aggregates all USSD event listeners.
        // You'll have to replace it's value with your custom UssdEventManager
        // class that extends Bitmarshals\InstantUssd\UssdEventManager
        "ussd_event_manager" => InstantUssd\UssdEventManager::class,

        "service_manager" => [
        // Internal InstantUssd config options
        // You don't need to change anything here
        ],
    ]
];
```
