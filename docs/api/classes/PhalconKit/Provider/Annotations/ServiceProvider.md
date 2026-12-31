
Registers the annotations reader service.

Adapter configuration is read from `annotations.driver`,
`annotations.default`, and `annotations.drivers.<driver>`. The memory
adapter is used when no adapter is configured, matching Phalcon's lightweight
default for applications that do not need persistent annotation caching.
`annotations.default.reader` selects the docblock or the attributes reader.

***

* Full name: `\PhalconKit\Provider\Annotations\ServiceProvider`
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

Register the shared `annotations` service.

```php
public register(\PhalconKit\Di\DiInterface $di): void
```

**Parameters:**

| Parameter | Type                           | Description |
|-----------|--------------------------------|-------------|
| `$di`     | **\PhalconKit\Di\DiInterface** |             |

***

### prepareDirectory

Return the folder with the trailing separator the native adapter needs,
because it joins the folder and the file name as they are.

```php
private static prepareDirectory(string $directory): string
```

* This method is **static**.
**Parameters:**

| Parameter    | Type       | Description |
|--------------|------------|-------------|
| `$directory` | **string** |             |

**Throws:**

When the folder cannot be created.
- [`ConfigurationException`](../../Exception/ConfigurationException.md)

***

### createReader

```php
private static createReader(mixed $reader): \Phalcon\Annotations\ReaderInterface
```

* This method is **static**.
**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$reader` | **mixed** |             |

**Throws:**

When the configured class is not an annotations reader.
- [`ConfigurationException`](../../Exception/ConfigurationException.md)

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
