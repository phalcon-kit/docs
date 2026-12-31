
Adds relationship-aware assignment, persistence, and export helpers.

Uses the initialized dirtyRelated array inherited from Phalcon\Mvc\Model.

PhalconKit models call `assignRelated()` before native model assignment so
request payloads can contain nested relationship data. The default behavior
remains permissive for backward compatibility: unknown relation-looking
payloads and non-whitelisted aliases are ignored so scalar model assignment
can continue through Phalcon. Applications that validate request payloads
more tightly can enable strict relationship assignment per model instance.

***

* Full name: `\PhalconKit\Mvc\Model\Traits\Relationship`

## Constants

| Constant                       | Visibility | Type  | Value                                                                                                                    |
|--------------------------------|------------|-------|--------------------------------------------------------------------------------------------------------------------------|
| `DEFAULT_RELATIONSHIP_OPTIONS` | private    | array | ['enforceDirectOwnership' => false, 'allowUnownedDirectRelationAdoption' => true, 'autoRestoreDirectRelations' => false] |

## Properties

### keepMissingRelated

```php
private array $keepMissingRelated
```

***
### strictRelatedAssignment

Whether relation-specific assignment mistakes should throw exceptions.

```php
private bool $strictRelatedAssignment
```

This flag does not make normal scalar model assignment strict. It only
affects payloads that are clearly intended for relationship handling,
such as known relation aliases, complex nested values, and relation list
items.

***
### relationshipContext

```php
private string $relationshipContext
```

***
### loadedRelated

Eager-loaded relationship values that should be readable/exportable
without being treated as pending related records to save.

```php
protected array<string,mixed> $loadedRelated
```

***

## Methods

### appendMessage

```php
public appendMessage(\Phalcon\Messages\MessageInterface $message): \Phalcon\Mvc\ModelInterface
```

* This method is **abstract**.
**Parameters:**

| Parameter  | Type                                   | Description |
|------------|----------------------------------------|-------------|
| `$message` | **\Phalcon\Messages\MessageInterface** |             |

***
### setStrictRelatedAssignment

Enable or disable strict validation for relationship payloads.

```php
public setStrictRelatedAssignment(bool $strictRelatedAssignment): void
```

Leave this disabled for legacy forms that may send extra nested data.
Enable it in API/resource layers where relation aliases are controlled by
explicit save-field policies and a malformed relation should fail loudly.

**Parameters:**

| Parameter                  | Type     | Description |
|----------------------------|----------|-------------|
| `$strictRelatedAssignment` | **bool** |             |

***
### isStrictRelatedAssignment

Return whether malformed relationship payloads should throw exceptions.

```php
public isStrictRelatedAssignment(): bool
```

***
### setRelationshipOptions

Replace the configured relationship behavior options.

```php
public setRelationshipOptions(array $options): void
```

The option group is intentionally stored in the shared model options
manager so applications can opt into stricter behavior per model without
changing generated relationship declarations.

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$options` | **array** |             |

***
### getRelationshipOptions

Return relationship options, optionally including a per-alias override.

```php
public getRelationshipOptions(?string $alias = null): array
```

**Parameters:**

| Parameter | Type        | Description |
|-----------|-------------|-------------|
| `$alias`  | **?string** |             |

***
### getConfiguredRelationshipOptions

Read relationship defaults from bootstrap config when available.

```php
private getConfiguredRelationshipOptions(): array<string,mixed>
```

The config path is intentionally feature-specific (`model.relationship`)
rather than part of the generic model options manager.

***
### getRelationshipOption

Return one configured relationship behavior option.

```php
public getRelationshipOption(string $option, ?string $alias = null, mixed $default = null): mixed
```

**Parameters:**

| Parameter  | Type        | Description |
|------------|-------------|-------------|
| `$option`  | **string**  |             |
| `$alias`   | **?string** |             |
| `$default` | **mixed**   |             |

***
### getRelationshipAliasOptions

```php
private getRelationshipAliasOptions(array $configured, string $alias): array
```

**Parameters:**

| Parameter     | Type       | Description |
|---------------|------------|-------------|
| `$configured` | **array**  |             |
| `$alias`      | **string** |             |

***
### setKeepMissingRelated

Set whether related records missing from a submitted list are kept.

```php
public setKeepMissingRelated(array<string,bool> $keepMissingRelated): void
```

Keys are relationship aliases (normalized case-insensitively); values are
true to keep missing records (the default for every alias) or false to
treat a submitted list as the complete set: missing has-many children are
deleted and missing many-to-many links are removed when the parent is
saved. Deletion goes through the related model, so its `delete`
permission still applies. Replaces the whole map for this instance.

**Parameters:**

| Parameter             | Type                   | Description            |
|-----------------------|------------------------|------------------------|
| `$keepMissingRelated` | **array<string,bool>** | Alias => keep missing. |

***
### getKeepMissingRelated

Return the aliases with an explicit keep-missing setting.

```php
public getKeepMissingRelated(): array<string,bool>
```

Aliases absent from the map keep missing related records.

**Return Value:**

Normalized alias => keep missing.

***
### getKeepMissingRelatedAlias

Whether related records missing from a submitted list are kept for an alias.

```php
public getKeepMissingRelatedAlias(string $alias): bool
```

Returns true unless the alias was set to false, either in code or by a
legacy `false` sentinel item in an assigned relation list.

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### setKeepMissingRelatedAlias

Set whether related records missing from a submitted list are kept for one alias.

```php
public setKeepMissingRelatedAlias(string $alias, bool $keepMissing): void
```

See `setKeepMissingRelated()` for what false removes on save.

**Parameters:**

| Parameter      | Type       | Description |
|----------------|------------|-------------|
| `$alias`       | **string** |             |
| `$keepMissing` | **bool**   |             |

***
### getRelationshipContext

Get the current relationship context

```php
public getRelationshipContext(): string
```

***
### setRelationshipContext

Set the current relationship context

```php
public setRelationshipContext(string $context): void
```

**Parameters:**

| Parameter  | Type       | Description |
|------------|------------|-------------|
| `$context` | **string** |             |

***
### getDirtyRelated

Return the dirtyRelated entities

```php
public getDirtyRelated(): array<string,mixed>
```

***
### setDirtyRelated

Set the dirtyRelated entities

```php
public setDirtyRelated(array $dirtyRelated): void
```

**Parameters:**

| Parameter       | Type      | Description |
|-----------------|-----------|-------------|
| `$dirtyRelated` | **array** |             |

***
### getDirtyRelatedAlias

Return the dirtyRelated entities

```php
public getDirtyRelatedAlias(string $alias): mixed
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### setDirtyRelatedAlias

Return the dirtyRelated entities

```php
public setDirtyRelatedAlias(string $alias, mixed $value): void
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |
| `$value`  | **mixed**  |             |

***
### hasDirtyRelated

Check whether the current entity has dirty related or not

```php
public hasDirtyRelated(): bool
```

***
### hasDirtyRelatedAlias

Check whether the current entity has dirty related or not

```php
public hasDirtyRelatedAlias(string $alias): bool
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### getLoadedRelated

Return the eager-loaded related entities

```php
public getLoadedRelated(): array<string,mixed>
```

***
### setLoadedRelated

Set the eager-loaded related entities

```php
public setLoadedRelated(array $loadedRelated): void
```

**Parameters:**

| Parameter        | Type      | Description |
|------------------|-----------|-------------|
| `$loadedRelated` | **array** |             |

***
### getLoadedRelatedAlias

Return eager-loaded related entities for one alias

```php
public getLoadedRelatedAlias(string $alias): mixed
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### setLoadedRelatedAlias

Set eager-loaded related entities for one alias

```php
public setLoadedRelatedAlias(string $alias, mixed $value): void
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |
| `$value`  | **mixed**  |             |

***
### hasLoadedRelatedAlias

Check whether an eager-loaded relation alias exists

```php
public hasLoadedRelatedAlias(string $alias): bool
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### setRelated

Store a related value in both Phalcon's native relation cache and
PhalconKit's read-only eager-loading cache.

```php
public setRelated(string $alias, mixed $records): \Phalcon\Mvc\ModelInterface
```

Phalcon 5.18's native eager loader calls this method while hydrating
`find(['eager' => [...]])` results. Mirroring the value keeps direct
property access, `getRelated()`, exports, and native
`isRelationshipLoaded()` checks consistent without marking the relation
for persistence.

**Parameters:**

| Parameter  | Type       | Description                             |
|------------|------------|-----------------------------------------|
| `$alias`   | **string** | Registered relationship alias.          |
| `$records` | **mixed**  | Related model, row, resultset, or null. |

**Return Value:**

The current model instance.

***
### normalizeRelationAlias

```php
private normalizeRelationAlias(string $alias): string
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |

***
### normalizeRelationAliases

```php
private normalizeRelationAliases(array $related): array
```

**Parameters:**

| Parameter  | Type      | Description |
|------------|-----------|-------------|
| `$related` | **array** |             |

***
### writeDeclaredRelatedAlias

```php
private writeDeclaredRelatedAlias(string $alias, mixed $value): void
```

**Parameters:**

| Parameter | Type       | Description |
|-----------|------------|-------------|
| `$alias`  | **string** |             |
| `$value`  | **mixed**  |             |

***
### assign

Assigns values to the model from an array, with options to control which fields are assigned.

```php
public assign(array $data, array|null $whiteList = null, array|null $dataColumnMap = null): \Phalcon\Mvc\ModelInterface
```

Handles related records using `assignRelated`. Nested relation maps are
omitted from native scalar assignment, whose map values must be field
names. Scalar maps and array/JSON attribute values retain native behavior.

**Parameters:**

| Parameter        | Type            | Description                                                                        |
|------------------|-----------------|------------------------------------------------------------------------------------|
| `$data`          | **array**       | The array of data to assign to the model.                                          |
| `$whiteList`     | **array\|null** | An optional array specifying which fields in the model can be assigned.            |
| `$dataColumnMap` | **array\|null** | An optional column map to transform external keys into internal model field names. |

**Return Value:**

Returns the updated ModelInterface instance.

**Throws:**

- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

***
### assignRelated

Assign relation payloads in `$data` to their relationship aliases.

```php
public assignRelated(array<array-key,mixed> $data, array|null $whiteList = null, array|null $dataColumnMap = null): \Phalcon\Mvc\ModelInterface
```

Each key that names a defined relation and passes `$whiteList` becomes
dirty related data that Phalcon saves with the parent:

- a model instance of the referenced class is used as is;
- an array of fields resolves an existing record by primary key, then by
  relation key (see `getEntityFromData()`), and assigns the fields to it,
  or builds a new record;
- a scalar is used as the value of the relation's referenced field;
- a list applies these rules to each item.

Related records missing from a submitted list are kept by default, so an
empty list changes nothing and is equivalent to omitting the alias. When
`getKeepMissingRelatedAlias()` is false, the list is the complete set: an
empty list removes every related record and missing ones are removed on
save. A boolean or `'true'`/`'false'` item in a list is a legacy sentinel
that sets that keep-missing flag for the alias; prefer configuring it in
code.

Direct-child ownership, adoption, and restore follow
`getRelationshipOptions()`. With `setStrictRelatedAssignment(true)`,
unsupported payload shapes are rejected instead of ignored.

**Parameters:**

| Parameter        | Type                       | Description                                                            |
|------------------|----------------------------|------------------------------------------------------------------------|
| `$data`          | **array<array-key,mixed>** | Relation aliases => payloads; other keys are ignored.                  |
| `$whiteList`     | **array\|null**            | Allowed aliases, optionally mapping an alias to its nested field list. |
| `$dataColumnMap` | **array\|null**            | Column map applied to nested records.                                  |

**Return Value:**

This model.

**Throws:**

With code 400 when an item is an instance
of the wrong model, an existing direct child belongs to another parent,
or strict assignment rejects the payload shape.
- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

***
### isRelatedAssignmentWhiteListed

Check whether a relation alias is allowed by a nested assignment whitelist.

```php
private isRelatedAssignmentWhiteListed(string $alias, array $whiteList): bool
```

The whitelist can contain relation aliases as plain values or as keys that
point to nested allowed fields. This mirrors existing PhalconKit save-field
payloads without forcing callers to choose one representation.

**Parameters:**

| Parameter    | Type       | Description |
|--------------|------------|-------------|
| `$alias`     | **string** |             |
| `$whiteList` | **array**  |             |

***
### isRelationPayload

Determine whether an unknown key carries relationship-shaped data.

```php
private isRelationPayload(mixed $value): bool
```

Scalar unknown keys are left to native model assignment. Complex values
are the only safe candidates for strict relationship-alias validation
because they are how REST/save payloads express nested relations.

**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$value`  | **mixed** |             |

***
### isModelAssignmentField

Check whether a non-relation assignment key is a known model field.

```php
private isModelAssignmentField(string $field, ?array $dataColumnMap = null): bool
```

Strict relationship assignment must not reject JSON/array columns or
mapped model attributes just because their values look like nested
relation payloads. The optional data column map is checked first because
callers may use external request keys that Phalcon maps before writing.

**Parameters:**

| Parameter        | Type       | Description |
|------------------|------------|-------------|
| `$field`         | **string** |             |
| `$dataColumnMap` | **?array** |             |

***
### isDirectOwnedRelationType

```php
private isDirectOwnedRelationType(?int $type): bool
```

**Parameters:**

| Parameter | Type     | Description |
|-----------|----------|-------------|
| `$type`   | **?int** |             |

***
### assertDirectRelatedRecordCanBeAssigned

```php
private assertDirectRelatedRecordCanBeAssigned(?string $alias, ?int $type, array $relationFields, array $referencedFields, \Phalcon\Mvc\EntityInterface $record): void
```

**Parameters:**

| Parameter           | Type                             | Description |
|---------------------|----------------------------------|-------------|
| `$alias`            | **?string**                      |             |
| `$type`             | **?int**                         |             |
| `$relationFields`   | **array**                        |             |
| `$referencedFields` | **array**                        |             |
| `$record`           | **\Phalcon\Mvc\EntityInterface** |             |

***
### getDirectRelatedOwnershipState

```php
private getDirectRelatedOwnershipState(array $relationFields, array $referencedFields, \Phalcon\Mvc\EntityInterface $record): string
```

**Parameters:**

| Parameter           | Type                             | Description |
|---------------------|----------------------------------|-------------|
| `$relationFields`   | **array**                        |             |
| `$referencedFields` | **array**                        |             |
| `$record`           | **\Phalcon\Mvc\EntityInterface** |             |

***
### isEmptyRelationValue

```php
private isEmptyRelationValue(mixed $value): bool
```

**Parameters:**

| Parameter | Type      | Description |
|-----------|-----------|-------------|
| `$value`  | **mixed** |             |

***
### isSameRelationValue

```php
private isSameRelationValue(mixed $expected, mixed $actual): bool
```

**Parameters:**

| Parameter   | Type      | Description |
|-------------|-----------|-------------|
| `$expected` | **mixed** |             |
| `$actual`   | **mixed** |             |

***
### prepareDirectRelatedRecordForSave

```php
private prepareDirectRelatedRecordForSave(\Phalcon\Mvc\Model\RelationInterface $relation, \Phalcon\Mvc\EntityInterface $record, ?string $alias, ?int $index = null): bool
```

**Parameters:**

| Parameter   | Type                                     | Description |
|-------------|------------------------------------------|-------------|
| `$relation` | **\Phalcon\Mvc\Model\RelationInterface** |             |
| `$record`   | **\Phalcon\Mvc\EntityInterface**         |             |
| `$alias`    | **?string**                              |             |
| `$index`    | **?int**                                 |             |

***
### preSaveRelatedRecords

Saves related records that must be stored prior to save the master record
 Refactored based on the native cphalcon version, so we can support :
 - combined keys on relationship definition
 - relationship context within the model messages based on the alias definition

```php
protected preSaveRelatedRecords(\Phalcon\Db\Adapter\AdapterInterface $connection, array<string,mixed> $related, \Phalcon\Support\Collection\CollectionInterface $visited): bool
```

A null belongs-to entry has no related model to persist. Its application
setter may already have cleared the foreign-key attributes; otherwise
those attributes stay unchanged. Keep the entry in Core's dirty cache
while allowing the master record's normal save and transaction lifecycle.

Only a `false` return rolls back here. An exception leaves the transaction
open for `doSave()`, which rolls it back exactly once; rolling back before
throwing would also undo a transaction the caller opened.

**Parameters:**

| Parameter     | Type                                                | Description                                                               |
|---------------|-----------------------------------------------------|---------------------------------------------------------------------------|
| `$connection` | **\Phalcon\Db\Adapter\AdapterInterface**            |                                                                           |
| `$related`    | **array<string,mixed>**                             | Related values indexed by alias; belongs-to values may be models or null. |
| `$visited`    | **\Phalcon\Support\Collection\CollectionInterface** |                                                                           |

**Throws:**

- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

***
### postSaveRelatedRecords

Processes the saving of related records for the current model.

```php
protected postSaveRelatedRecords(\Phalcon\Db\Adapter\AdapterInterface $connection, array|object[]|\Phalcon\Mvc\ModelInterface[] $related, \Phalcon\Support\Collection\CollectionInterface $visited): bool
```

Performs operations based on relationship types such as HAS_MANY, HAS_ONE, HAS_MANY_THROUGH, etc.
Handles automatic deletion of missing related records and ensures correct binding and transaction management.
As in preSaveRelatedRecords(), only a `false` return rolls back here; doSave() rolls back after an exception.

NOTE: we need this, this behavior only happens:
- in many-to-many nodes
Fix uniqueness on combined keys in node entities, and possibly more...

**Parameters:**

| Parameter     | Type                                                | Description                                                  |
|---------------|-----------------------------------------------------|--------------------------------------------------------------|
| `$connection` | **\Phalcon\Db\Adapter\AdapterInterface**            | Database connection instance used for transactions.          |
| `$related`    | **array\|object[]\|\Phalcon\Mvc\ModelInterface[]**  | Related records to be saved, provided as arrays or objects.  |
| `$visited`    | **\Phalcon\Support\Collection\CollectionInterface** | A collection of already visited models to prevent recursion. |

**Return Value:**

Returns true on successful processing of related records, false if an error occurs.

**Throws:**

Throws an exception if there are no defined relations for a given alias or if invalid data types are provided.
- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

**See Also:**

* https://forum.phalconphp.com/discussion/2190/many-to-many-expected-behaviour
* http://stackoverflow.com/questions/23374858/update-a-records-n-n-relationships
* https://github.com/phalcon/cphalcon/issues/2871

***
### postSaveRelatedRecordsAfter

Save direct (has-one/has-many) related records after the parent is saved.

```php
public postSaveRelatedRecordsAfter(\Phalcon\Mvc\Model\RelationInterface $relation, array|object[]|\Phalcon\Mvc\ModelInterface[] $relatedRecords, \Phalcon\Support\Collection\CollectionInterface $visited): bool|null
```

Each record is checked against the direct-ownership policy, receives the
parent's key values in its referenced fields, and is saved. A failed save
or an exception thrown while saving a record is reported as a message on
this model under the relation alias, and the method returns false so the
caller rolls back the save. Through relations are skipped.

**Parameters:**

| Parameter         | Type                                                | Description                                              |
|-------------------|-----------------------------------------------------|----------------------------------------------------------|
| `$relation`       | **\Phalcon\Mvc\Model\RelationInterface**            | The relation being saved.                                |
| `$relatedRecords` | **array\|object[]\|\Phalcon\Mvc\ModelInterface[]**  | Related records to save.                                 |
| `$visited`        | **\Phalcon\Support\Collection\CollectionInterface** | Records already visited in this save, to prevent cycles. |

**Return Value:**

True when every record saved, false when one failed,
null for a through relation.

***
### postSaveRelatedThroughAfter

Save many-to-many and has-one-through targets and their link rows.

```php
public postSaveRelatedThroughAfter(\Phalcon\Mvc\Model\RelationInterface $relation, array|object[]|\Phalcon\Mvc\ModelInterface[] $relatedRecords, \Phalcon\Support\Collection\CollectionInterface $visited): bool|null
```

Each target record is saved (so submitted fields update the shared
target), then a link row is created for it; a has-one-through relation
reuses its single existing link row. A failed save is reported as a
message under the relation alias and returns false. Exceptions, such as a
database error, propagate; `Model::doSave()` rolls back the save's
transaction before rethrowing. Links that already existed are handled by
`postSaveRelatedRecords()` before this method runs.

**Parameters:**

| Parameter         | Type                                                | Description                                              |
|-------------------|-----------------------------------------------------|----------------------------------------------------------|
| `$relation`       | **\Phalcon\Mvc\Model\RelationInterface**            | The relation being saved.                                |
| `$relatedRecords` | **array\|object[]\|\Phalcon\Mvc\ModelInterface[]**  | Target records not yet linked.                           |
| `$visited`        | **\Phalcon\Support\Collection\CollectionInterface** | Records already visited in this save, to prevent cycles. |

**Return Value:**

True when every target and link saved, false when one
failed, null when the relation is not a through relation.

***
### findFirstByPrimaryKeys

Find the first record by its primary key attributes.

```php
public findFirstByPrimaryKeys(array $data, string|null $modelClass): \Phalcon\Mvc\ModelInterface|\Phalcon\Mvc\Model\Row|null
```

Values are bound in metadata column order, independently of payload key
order. Models without primary keys and incomplete key payloads do not
trigger a lookup. This helper does not authorize the returned record.

**Parameters:**

| Parameter     | Type             | Description                                                                                       |
|---------------|------------------|---------------------------------------------------------------------------------------------------|
| `$data`       | **array**        | The data containing the primary key values.                                                       |
| `$modelClass` | **string\|null** | The class name of the model to search for. If not provided, the current model class will be used. |

**Return Value:**

The found record entity, or null when no complete key or record exists.

***
### getEntityFromData

Get the entity object from the given data.

```php
public getEntityFromData(array $data, array $configuration = []): \Phalcon\Mvc\ModelInterface|\Phalcon\Mvc\Model\Row|null
```

It will try to find the existing record and then assign the new data.
- Will first try using the primary key of the related record
- Then will try using the defined relationship fields using the relationship alias
Existing direct children resolved by either lookup are checked against
the configured ownership/adoption policy before any data is assigned.
Empty key definitions never perform an unconstrained record lookup.

**Parameters:**

| Parameter        | Type      | Description                                                                                                                                                                                                                                                      |
|------------------|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `$data`          | **array** | The data array.                                                                                                                                                                                                                                                  |
| `$configuration` | **array** | The configuration options.
- alias: The alias name.
- fields: The fields array.
- modelClass: The model class.
- readFields: The read fields array.
- type: The relationship type.
- whiteList: The whitelist array.
- dataColumnMap: The data column map array. |

**Return Value:**

The entity object or null if not found.

**Throws:**

When configuration is invalid or an existing direct child violates the ownership policy.
- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

***
### appendMessages

```php
public appendMessages(array $messages = [], ?string $context = null, ?int $index = null): void
```

**Parameters:**

| Parameter   | Type        | Description |
|-------------|-------------|-------------|
| `$messages` | **array**   |             |
| `$context`  | **?string** |             |
| `$index`    | **?int**    |             |

***
### appendMessagesFromRecord

Appends messages from a record to the current messages container.

```php
public appendMessagesFromRecord(\Phalcon\Mvc\ModelInterface|null $record = null, string|null $context = null, int|null $index = null): void
```

**Parameters:**

| Parameter  | Type                                  | Description                                                          |
|------------|---------------------------------------|----------------------------------------------------------------------|
| `$record`  | **\Phalcon\Mvc\ModelInterface\|null** | The record from which to append the messages.                        |
| `$context` | **string\|null**                      | The context in which the messages should be added. Defaults to null. |
| `$index`   | **int\|null**                         | The index at which the messages should be added. Defaults to 0.      |

***
### appendMessagesFromResultset

Append messages from a resultset to the current message container.

```php
public appendMessagesFromResultset(\Phalcon\Mvc\Model\ResultsetInterface|null $resultset = null, string|null $context = null, int|null $index = null): void
```

**Parameters:**

| Parameter    | Type                                            | Description                                                                                                                          |
|--------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `$resultset` | **\Phalcon\Mvc\Model\ResultsetInterface\|null** | The resultset containing the messages to be appended. If not provided, no messages will be appended.                                 |
| `$context`   | **string\|null**                                | The context to assign to the appended messages. If not provided, the default context will be used.                                   |
| `$index`     | **int\|null**                                   | The index at which the messages should be inserted in the messages array. If not provided, the messages will be appended at the end. |

***
### appendMessagesFromRecordList

Appends messages from a record list to the current message container.

```php
public appendMessagesFromRecordList(iterable|null $recordList = null, string|null $context = null, int|null $index = null): void
```

**Parameters:**

| Parameter     | Type               | Description                                  |
|---------------|--------------------|----------------------------------------------|
| `$recordList` | **iterable\|null** | The list of records to append messages from. |
| `$context`    | **string\|null**   | The context to associate with the messages.  |
| `$index`      | **int\|null**      | The index to use for the messages.           |

***
### rebuildMessageContext

Rebuilds the message context.

```php
public rebuildMessageContext(\Phalcon\Messages\Message $message, string|null $context = null): string
```

This method appends the given context to the previous context stored in the message metadata.
If there is no previous context, only the given context is returned.

**Parameters:**

| Parameter  | Type                          | Description                                           |
|------------|-------------------------------|-------------------------------------------------------|
| `$message` | **\Phalcon\Messages\Message** | The message object whose context needs to be rebuilt. |
| `$context` | **string\|null**              | The context to be appended.                           |

**Return Value:**

The rebuilt context

***
### rebuildMessageIndex

Rebuilds the message index.

```php
public rebuildMessageIndex(\Phalcon\Messages\Message $message, int|null $index = null): string
```

This method constructs the new message index based on the provided $index argument
and the previous index stored in the message's metadata. It returns the new index
as a string.

**Parameters:**

| Parameter  | Type                          | Description                                               |
|------------|-------------------------------|-----------------------------------------------------------|
| `$message` | **\Phalcon\Messages\Message** | The message object for which the index is being rebuilt.  |
| `$index`   | **int\|null**                 | The new index to be assigned to the message. Can be null. |

**Return Value:**

The new index as a string

***
### relatedToArray

Retrieves the related records as an array.

```php
public relatedToArray(array|null $columns = null, bool $useGetter = true): array<string,mixed>
```

If $columns is provided, only the specified columns will be included in the array.
If $useGetter is set to true, it will use the getter methods of the related records.

**Parameters:**

| Parameter    | Type            | Description                                                                     |
|--------------|-----------------|---------------------------------------------------------------------------------|
| `$columns`   | **array\|null** | (optional) The columns to include in the array for each related record          |
| `$useGetter` | **bool**        | (optional) Whether to use getter methods of the related records (default: true) |

**Return Value:**

The related records as an array

***
### getRelated

Overriding default phalcon getRelated in order to fix an important issue
where the related record is being stored into the "related" property and then
passed from the collectRelatedToSave and is mistakenly saved without the user consent

```php
public getRelated(string $alias, mixed $arguments = null): mixed
```

**Parameters:**

| Parameter    | Type       | Description                                                                                                                                                                                                                           |
|--------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `$alias`     | **string** |                                                                                                                                                                                                                                       |
| `$arguments` | **mixed**  |
Values populated by Phalcon 5.18's native eager loader are returned from
PhalconKit's read-only cache. Uncached relationships continue through
the models manager so they are never added to Phalcon's dirty relation
save pipeline. |

**Return Value:**

Cached related data or the models manager query result.

**Throws:**

- [`InvalidArgumentException`](../../../Exception/InvalidArgumentException.md)

***
### toArray

Returns the instance as an array representation

```php
public toArray(array $columns = null, bool $useGetter = true): array
```

**Parameters:**

| Parameter    | Type      | Description |
|--------------|-----------|-------------|
| `$columns`   | **array** |             |
| `$useGetter` | **bool**  |             |

***
