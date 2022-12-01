# supercell-swf

Class for managing export names.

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

[lib/exports.ts:10](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L10)

___

### idsList

• `Private` **idsList**: `number`[] = `[]`

#### Defined in

[lib/exports.ts:9](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L9)

## Methods

### addExport

▸ **addExport**(`id`, `name`): [`Exports`](../wiki/Exports)

Adds a new export name.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Object ID |
| `name` | `string` | Export name |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[lib/exports.ts:58](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L58)

___

### clone

▸ **clone**(): [`Exports`](../wiki/Exports)

Clones a Exports storage object.

#### Returns

[`Exports`](../wiki/Exports)

Exports clone

#### Defined in

[lib/exports.ts:146](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L146)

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

[lib/exports.ts:133](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L133)

___

### getExports

▸ **getExports**(): `string`[]

Gives all export names.

#### Returns

`string`[]

Array of export names

#### Defined in

[lib/exports.ts:95](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L95)

___

### getExportsById

▸ **getExportsById**(`id`): `string`[]

Returns all export names associated with given ID.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Object ID |

#### Returns

`string`[]

Array of export names

#### Defined in

[lib/exports.ts:114](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L114)

___

### getIds

▸ **getIds**(): `number`[]

Gives all IDs.

#### Returns

`number`[]

Array of IDs

#### Defined in

[lib/exports.ts:104](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L104)

___

### load

▸ **load**(`swf`): [`Exports`](../wiki/Exports)

Method that loads a exprot names from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[lib/exports.ts:18](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L18)

___

### removeExport

▸ **removeExport**(`toRemove`): [`Exports`](../wiki/Exports)

Removes an ID (and all export names associated with it) or an export name.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `toRemove` | `string` \| `number` | ID or export name to be removed |

#### Returns

[`Exports`](../wiki/Exports)

Current Exports object

#### Defined in

[lib/exports.ts:70](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L70)

___

### save

▸ **save**(`swf`): `void`

Method that writes export names to SWF buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SuperecellSWF instance |

#### Returns

`void`

#### Defined in

[lib/exports.ts:41](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/exports.ts#L41)
