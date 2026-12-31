
Registers the ReCaptcha verifier service.

The provider reads `reCaptcha` config and applies optional hostname, Android
package, action, and score-threshold expectations to the verifier. Keeping
those expectations in config makes controller validation logic smaller and
keeps bot-protection policy centralized.

***

* Full name: `\PhalconKit\Provider\ReCaptcha\ServiceProvider`
* Parent class: [`\PhalconKit\Provider\AbstractServiceProvider`](../AbstractServiceProvider.md)

## Properties

### serviceName

Stable DI service name managed by this provider.

```php
protected string $serviceName
```

This value is part of the provider contract because controllers, tasks,
other injectables, and replacement providers resolve services by name.
Concrete providers must set it to a non-empty value.

***

## Methods

### register

Register the shared `reCaptcha` service.

```php
public register(\PhalconKit\Di\DiInterface $di): void
```

`reCaptcha.secret` must be a non-empty string; the string `"0"` is valid.
A custom `reCaptcha.requestMethod` must implement ReCaptcha's typed
RequestMethod interface. Resolving the service validates its options.
The expected hostname, APK package name, and action are only checked when
they are configured; `null` and an empty string both mean "not configured".

**Parameters:**

| Parameter | Type                           | Description |
|-----------|--------------------------------|-------------|
| `$di`     | **\PhalconKit\Di\DiInterface** |             |

**Throws:**

When the service is resolved without a secret.
- [`RuntimeException`](https://www.php.net/manual/en/class.runtimeexception.php){:target="_blank"}

***

## Inherited methods

### __construct

Stores the DI container and prepares the provider for registration.

```php
public __construct(\PhalconKit\Di\DiInterface $di): mixed
```

The constructor intentionally requires `PhalconKit\Di\DiInterface` so
providers can rely on typed service helpers during configuration and
registration.

**Parameters:**

| Parameter | Type                           | Description |
|-----------|--------------------------------|-------------|
| `$di`     | **\PhalconKit\Di\DiInterface** |             |

**Throws:**

When a concrete provider does not define a
non-empty service name.
- [`LogicException`](../../Exception/LogicException.md)

***

### getName

Returns the DI service name managed by this provider.

```php
public getName(): string
```

***

### boot

Optional post-registration hook.

```php
public boot(): void
```

The base implementation is intentionally empty. Custom bootstraps or
application code may call this method for provider-specific startup work
after all services have been registered.

***

### configure

Optional provider-local configuration hook.

```php
public configure(): void
```

This runs during construction after DI has been stored and before
`register()` is called. Use it to normalize provider options or prepare
lightweight state; service creation belongs in `register()`.

***
