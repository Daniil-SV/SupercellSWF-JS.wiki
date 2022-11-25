# Class: MovieClipModifier

Frame modifier. Has an ID and can only be used in MovieClips.
Attached to binds and used in frames to indicate some other behavior in frame

## Table of contents

### Constructors

- [constructor](../wiki/MovieClipModifier#constructor)

### Properties

- [modifier](../wiki/MovieClipModifier#modifier)

### Methods

- [clone](../wiki/MovieClipModifier#clone)
- [fromJSON](../wiki/MovieClipModifier#fromjson)
- [load](../wiki/MovieClipModifier#load)
- [save](../wiki/MovieClipModifier#save)
- [toJSON](../wiki/MovieClipModifier#tojson)

## Constructors

### constructor

• **new MovieClipModifier**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`MovieClipModifier`](../wiki/MovieClipModifier), ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"``\>\> |

#### Defined in

[src/lib/movie_clip/modifier.ts:30](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L30)

## Properties

### modifier

• **modifier**: [`MODIFIERS`](../wiki/MODIFIERS) = `MODIFIERS.MASK`

Modifier type

#### Defined in

[src/lib/movie_clip/modifier.ts:28](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L28)

## Methods

### clone

▸ **clone**(): [`MovieClipModifier`](../wiki/MovieClipModifier)

Clones MovieClipModifier object.

#### Returns

[`MovieClipModifier`](../wiki/MovieClipModifier)

Сloned MovieClipModifier

#### Defined in

[src/lib/movie_clip/modifier.ts:102](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L102)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClipModifier`](../wiki/MovieClipModifier)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`MovieClipModifier`](../wiki/MovieClipModifier)

#### Defined in

[src/lib/movie_clip/modifier.ts:93](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L93)

___

### load

▸ **load**(`tag`, `swf`): [`MovieClipModifier`](../wiki/MovieClipModifier)

Method that loads a Modifier tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | Modifier tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`MovieClipModifier`](../wiki/MovieClipModifier)

Current Modifier instance

#### Defined in

[src/lib/movie_clip/modifier.ts:40](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L40)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes Modifier tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | object ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`void`

#### Defined in

[src/lib/movie_clip/modifier.ts:66](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L66)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `modifier` | `string` |

#### Defined in

[src/lib/movie_clip/modifier.ts:87](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L87)
