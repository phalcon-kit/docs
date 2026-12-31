
Generates a TypeScript folder of models, interfaces, and services from the database schema.

Generated models and services extend `AbstractModel` and `AbstractService`.
These two base files belong to the application: they are created when missing
and never overwritten, even with `--force`, so shared behavior such as HTTP
calls and authentication can be added there.

***

* Full name: `\PhalconKit\Modules\Cli\Tasks\TsScaffoldTask`
* Parent class: [`\PhalconKit\Modules\Cli\Task`](../Task.md)

## Properties

### cliDoc

```php
public string $cliDoc
```

***

### path

```php
public string $path
```

***

### servicesPath

```php
public string $servicesPath
```

***

### modelsPath

```php
public string $modelsPath
```

***

### abstractsPath

```php
public string $abstractsPath
```

***

### interfacesPath

```php
public string $interfacesPath
```

***

## Methods

### getDefinitionsAction

```php
public getDefinitionsAction(string $name): array
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$name`   | **string** |             |

***

### generateExportsAction

Export every TypeScript file of the `--directory` folder from its `index.ts`.

```php
public generateExportsAction(): array{exports: list<string>, filePath: string, saved: bool}
```

Only files that export a symbol with their own name are listed, which leaves
out tests, declaration files, and helpers. Exports missing from an existing
index are appended, so lines added by the application are kept; `--force`
rewrites the file. Interfaces use `export type`, which compilers that
transpile files one by one require; the `export` lines that earlier versions
wrote for them are corrected.

**Return Value:**

`saved` is
false when the index is already up to date.

**Throws:**

If a file cannot be read or the index cannot be written.
- [`RuntimeException`](../../../Exception/RuntimeException.md)

***

### getExportKeyword

Keyword that exports the symbol named like its file, or null when the file has no such export.

```php
private getExportKeyword(string $name, string $source): ?string
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$name`   | **string** |             |
| `$source` | **string** |             |

***

### readFile

```php
private readFile(string $file): string
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$file`   | **string** |             |

**Throws:**

If the file cannot be read.
- [`RuntimeException`](../../../Exception/RuntimeException.md)

***

### getDirectory

Folder selected with `--directory`, with a trailing slash; defaults to `$path`.

```php
private getDirectory(): string
```

***

### runAction

```php
public runAction(): array
```

***

### appendExport

```php
public appendExport(array $definitions, array& $exports): void
```

**Parameters:**

| Parameter      | Type      | Description |
|----------------|-----------|-------------|
| `$definitions` | **array** |             |
| `$exports`     | **array** |             |

***

### createBaseModelOutput

Creates the base class that every generated model extends.

```php
public createBaseModelOutput(): string
```

***

### createBaseServiceOutput

Creates the base class that every generated service extends.

```php
public createBaseServiceOutput(): string
```

It describes the endpoint and builds its URLs. Sending requests is left to
the application, which chooses its HTTP client and authentication.

***

### createInterfaceOutput

```php
public createInterfaceOutput(array $definitions, array $columns): string
```

**Parameters:**

| Parameter      | Type      | Description |
|----------------|-----------|-------------|
| `$definitions` | **array** |             |
| `$columns`     | **array** |             |

***

### createAbstractOutput

Creates a typescript abstract model output based on the given definitions.

```php
public createAbstractOutput(array $definitions, array $columns): string
```

**Parameters:**

| Parameter      | Type      | Description |
|----------------|-----------|-------------|
| `$definitions` | **array** |             |
| `$columns`     | **array** |             |

***

### createModelOutput

Creates a typescript model output based on the given definitions.

```php
public createModelOutput(array $definitions, array $related): string
```

**Parameters:**

| Parameter      | Type      | Description |
|----------------|-----------|-------------|
| `$definitions` | **array** |             |
| `$related`     | **array** |             |

***

### createServiceOutput

```php
public createServiceOutput(array $definitions): string
```

**Parameters:**

| Parameter      | Type      | Description |
|----------------|-----------|-------------|
| `$definitions` | **array** |             |

***

### getRelatedImportItems

```php
public getRelatedImportItems(array $related): string
```

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$related` | **array** |             |

***

### getRelatedDefaultItems

Returns a formatted string representation of the related default items.

```php
public getRelatedDefaultItems(array $related): string
```

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$related` | **array** |             |

***

### getRelatedMapItems

Returns a formatted string representation of the related map items.

```php
public getRelatedMapItems(array $related): string
```

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$related` | **array** |             |

***

### getRelatedProperties

Returns a formatted string representation of the related map items.

```php
public getRelatedProperties(array $related): string
```

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$related` | **array** |             |

***

### getPropertyItems

Returns a formatted string representation of the property items.

```php
public getPropertyItems(\Phalcon\Contracts\Db\Column[] $columns): string
```

**Parameters:**

| Parameter  | Type                               | Description                 |
|------------|------------------------------------|-----------------------------|
| `$columns` | **\Phalcon\Contracts\Db\Column[]** | An array of column objects. |

**Return Value:**

A string representation of the property items.

***

### getRelatedMeta

```php
public getRelatedMeta(string $modelClassName): array
```

**Parameters:**

| Parameter         | Type       | Description |
|-------------------|------------|-------------|
| `$modelClassName` | **string** |             |

***

### getColumnTsType

```php
public getColumnTsType(\Phalcon\Contracts\Db\Column $column): string
```

**Parameters:**

| Parameter | Type                             | Description |
|-----------|----------------------------------|-------------|
| `$column` | **\Phalcon\Contracts\Db\Column** |             |

***

### getDefaultValue

```php
public getDefaultValue(\Phalcon\Contracts\Db\Column $column, string $type): ?string
```

**Parameters:**

| Parameter | Type                             | Description |
|-----------|----------------------------------|-------------|
| `$column` | **\Phalcon\Contracts\Db\Column** |             |
| `$type`   | **string**                       |             |

***

### getColumnName

```php
public getColumnName(string $name): string
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$name`   | **string** |             |

***

### getTableName

```php
public getTableName(string $name): string
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$name`   | **string** |             |

***

### getModelsNamespace

Namespace of the PHP models whose relationships the generated TypeScript mirrors.

```php
public getModelsNamespace(): string
```

Reads `--namespace` (the application's root namespace, such as `App`)
and appends `\\Models`; defaults to Core's `PhalconKit\\Models`. A table
without a model class in that namespace is generated without relations.

***

### getModelInstance

```php
public getModelInstance(string $modelClassName): \PhalconKit\Mvc\Model
```

**Parameters:**

| Parameter         | Type       | Description |
|-------------------|------------|-------------|
| `$modelClassName` | **string** |             |

***

### getModelNameFromClassName

```php
public getModelNameFromClassName(string $className): string
```

**Parameters:**

| Parameter    | Type       | Description |
|--------------|------------|-------------|
| `$className` | **string** |             |

***

### saveFile

Write a file, creating its folder. An existing file is replaced only once
the new content is completely written.

```php
public saveFile(string $file, string $text, bool $force = false): bool
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$file`   | **string** |             |
| `$text`   | **string** |             |
| `$force`  | **bool**   |             |

**Return Value:**

False when the file exists and `$force` is false.

**Throws:**

If the file cannot be written.
- [`RuntimeException`](../../../Exception/RuntimeException.md)

***

## Inherited methods

### beforeExecuteRoute

Parse task-specific arguments and options with this task's `cliDoc`.

```php
public beforeExecuteRoute(): void
```

Bootstrap already parsed the global options (`--format`, `--quiet`,
`--debug`, ...) and stored them as named dispatcher parameters. The task
parser therefore receives only the module, task, action, and positional
tokens, so global options never reach a task usage string that does not
declare them. Parsed task values are stored as camelCase dispatcher
parameters, for example `--password-stdin` becomes `passwordStdin`.

Long options that Docopt parsed (`--force`, `--table=<table>`,
`--table <table>`) are then removed from the positional action
arguments, so `cli scaffold models --force` calls the action without a
`"--force"` argument. Other positional tokens, including named Docopt
arguments such as `<key>`, are kept in order.

Invalid task arguments make Docopt print the task usage and exit with a
non-zero status. Parsing is skipped when `shouldParseUsage()` returns
false, which it does for the `help` action.

***

### shouldParseUsage

Whether `beforeExecuteRoute()` should parse the dispatch with `cliDoc`.

```php
protected shouldParseUsage(): bool
```

Returns false for the `help` action, and for the default `main` action
when the task keeps this class's `mainAction()` (which only prints the
usage). `phalcon-kit cli <task> help` and `phalcon-kit cli <task>` then
print the usage and exit with status 0 even when the usage does not
declare those commands. Override it in tasks that are only reached by
dispatcher forwards, or that parse their own arguments.

***

### removeParsedOptionTokens

Remove long-option tokens that Docopt accepted from positional arguments.

```php
protected removeParsedOptionTokens(list $tokens, array<array-key,mixed> $parsed): list
```

A token is removed when it is `--name` or `--name=value` and `--name`
is a key of the Docopt result. For `--name value`, the following token is
removed too when Docopt returned a string value for that option. A bare
`--` ends option processing: it and every later token are kept, matching
Docopt's `<params>` list. Short options and unknown tokens are kept
unchanged.

**Parameters:**

| Parameter | Type                       | Description                         |
|-----------|----------------------------|-------------------------------------|
| `$tokens` | **list**                   | Positional tokens after the action. |
| `$parsed` | **array<array-key,mixed>** | Docopt result keyed by usage name.  |

***

### getTaskArgv

Build the argument vector parsed by the task-level Docopt usage.

```php
protected getTaskArgv(): list<string>
```

The vector is rebuilt from the dispatcher instead of `$_SERVER['argv']`:
`[module, task, action, ...positional tokens]`. Positional tokens are the
integer-keyed dispatcher parameters that Bootstrap left after consuming
its global options; named parameters such as `format` or `quiet` are
excluded.

***

### getPositionalParameters

Return the integer-keyed dispatcher parameters in argument order.

```php
protected getPositionalParameters(): list
```

These are the tokens after the action that Bootstrap did not consume as
global options.

***

### helpAction

```php
public helpAction(): void
```

***

### mainAction

```php
public mainAction(): ?array
```

***

### afterExecuteRoute

Handle rest response automagically

```php
public afterExecuteRoute(\Phalcon\Cli\Dispatcher $dispatcher): void
```

**Parameters:**

| Parameter     | Type                        | Description |
|---------------|-----------------------------|-------------|
| `$dispatcher` | **\Phalcon\Cli\Dispatcher** |             |

**Throws:**

- [`CliException`](../../../Exception/CliException.md)

***

### normalizeCliPayload

Normalize values before CLI output serializers see them.

```php
protected normalizeCliPayload(mixed $payload): mixed
```

Phalcon message objects are useful inside the framework but are opaque for
JSON automation. This helper recursively converts them into scalar arrays
while leaving other payload values unchanged.

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$payload` | **mixed** |             |

***

### normalizeCliMessages

Normalize a list of model messages and optionally add a fallback entry.

```php
protected normalizeCliMessages(iterable $messages, ?string $fallbackMessage = null): list<array{message: string, field: string|null, type: string|null, code: int|null}>
```

**Parameters:**

| Parameter          | Type         | Description                                |
|--------------------|--------------|--------------------------------------------|
| `$messages`        | **iterable** | Messages returned by a model or resultset. |
| `$fallbackMessage` | **?string**  |                                            |

***
