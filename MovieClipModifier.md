# Class: MovieClipModifier

Frame modifier. Has an ID and can only be used in MovieClips.
Attached to binds and used in frames to indicate some other behavior in frame.

**`Example`**

```ts
// Initializing an Class with "Mask" type.
let modifier = new MovieClipModifier({
		modifier: MODIFIERS.MASK
});
```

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
| `options?` | `Partial`<`Omit`<[`MovieClipModifier`](../wiki/MovieClipModifier), ``"load"`` \| ``"save"`` \| ``"clone"`` \| ``"toJSON"`` \| ``"fromJSON"``\>\> |

#### Defined in

[lib/movie_clip/modifier.ts:45](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L45)

## Properties

### modifier

• **modifier**: [`MODIFIERS`](../wiki/MODIFIERS) = `MODIFIERS.MASK`

Modifier type

#### Defined in

[lib/movie_clip/modifier.ts:43](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L43)

## Methods

### clone

▸ **clone**(): [`MovieClipModifier`](../wiki/MovieClipModifier)

Clones MovieClipModifier object.

#### Returns

[`MovieClipModifier`](../wiki/MovieClipModifier)

Сloned MovieClipModifier

#### Defined in

[lib/movie_clip/modifier.ts:110](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L110)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClipModifier`](../wiki/MovieClipModifier)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`MovieClipModifier`](../wiki/MovieClipModifier)

#### Defined in

[lib/movie_clip/modifier.ts:120](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L120)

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

[lib/movie_clip/modifier.ts:57](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L57)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes Modifier tag to SWF buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | object ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`void`

#### Defined in

[lib/movie_clip/modifier.ts:84](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L84)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `modifier` | `string` |

#### Defined in

[lib/movie_clip/modifier.ts:114](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L114)
