# SurfacePHP Push

Remote notification registration, presentation and delivery. Install `surfacephp/push` from a private Composer repository
and rebuild your native app. The package selects the NSH `push`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Push\Push;

Push::available($then);
```

Delivery requires a configured platform push provider and signing entitlements. Call nextEvent again after each delivery; complete background deliveries by ID.

Asynchronous calls return a request ID. `$then` receives the result and a nullable error string.
