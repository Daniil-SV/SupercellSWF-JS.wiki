# supercell-swf

Class for managing export names

## Table of contents

### Constructors

- [constructor](../wiki/Exports#constructor)

### Properties

- [exportsList](../wiki/Exports#exportslist)
- [idsList](../wiki/Exports#idslist)

### Methods

- [addExport](../wiki/Exports#addexport)
- [clone](../wiki/Exports#clone)
- [getExportId](../wiki/Exports#getexportid)
- [getExports](../wiki/Exports#getexports)
- [getExportsById](../wiki/Exports#getexportsbyid)
- [getIds](../wiki/Exports#getids)
- [load](../wiki/Exports#load)
- [removeExport](../wiki/Exports#removeexport)
- [save](../wiki/Exports#save)

## Constructors

### constructor

• **new Exports**()

## Properties

### exportsList

• `Private` **exportsList**: `string`[] = `[]`

#### Defined in

[src/lib/exports.ts:8](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L8)

___

### idsList

• `Private` **idsList**: `number`[] = `[]`

#### Defined in

[src/lib/exports.ts:7](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L7)

## Methods

### addExport

▸ **addExport**(`id`, `name`): [`Exports`](../wiki/Exports)

Adds a new export name

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Object ID |
| `name` | `string` | Export name |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[src/lib/exports.ts:53](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L53)

___

### clone

▸ **clone**(): [`Exports`](../wiki/Exports)

Clones a Exports storage object

#### Returns

[`Exports`](../wiki/Exports)

Exports clone

#### Defined in

[src/lib/exports.ts:135](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L135)

___

### getExportId

▸ **getExportId**(`exportName`): `number`

Returns ID of given export name. Returns undefind if name is not found.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `exportName` | `string` | Export name whose ID need to find |

#### Returns

`number`

Export name ID

#### Defined in

[src/lib/exports.ts:123](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L123)

___

### getExports

▸ **getExports**(): `string`[]

Gives all export names

#### Returns

`string`[]

Array of export names

#### Defined in

[src/lib/exports.ts:88](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L88)

___

### getExportsById

▸ **getExportsById**(`id`): `string`[]

Returns all export names associated with given ID

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Object ID |

#### Returns

`string`[]

Array of export names

#### Defined in

[src/lib/exports.ts:105](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L105)

___

### getIds

▸ **getIds**(): `number`[]

Gives all IDs

#### Returns

`number`[]

Array of IDs

#### Defined in

[src/lib/exports.ts:96](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L96)

___

### load

▸ **load**(`swf`): [`Exports`](../wiki/Exports)

Method that loads a exprot names from a buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[src/lib/exports.ts:15](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L15)

___

### removeExport

▸ **removeExport**(`toRemove`): [`Exports`](../wiki/Exports)

Removes an ID (and all export names associated with it) or an export name

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `toRemove` | `string` \| `number` | ID or export name to be removed |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[src/lib/exports.ts:64](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L64)

___

### save

▸ **save**(`swf`): `void`

Method that writes export names to buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SuperecellSWF instance |

#### Returns

`void`

#### Defined in

[src/lib/exports.ts:37](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/exports.ts#L37)
