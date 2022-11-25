# Class: MovieClip

Objects with animation that user can always see.
For transformation, it can use all objects that have IDs, including objects similar to itself.
Also has ID.

## Table of contents

### Constructors

- [constructor](../wiki/MovieClip#constructor)

### Properties

- [bankIndex](../wiki/MovieClip#bankindex)
- [binds](../wiki/MovieClip#binds)
- [framerate](../wiki/MovieClip#framerate)
- [frames](../wiki/MovieClip#frames)
- [hasBlend](../wiki/MovieClip#hasblend)
- [nineSlice](../wiki/MovieClip#nineslice)

### Methods

- [clone](../wiki/MovieClip#clone)
- [fromJSON](../wiki/MovieClip#fromjson)
- [load](../wiki/MovieClip#load)
- [save](../wiki/MovieClip#save)
- [toBank](../wiki/MovieClip#tobank)
- [toJSON](../wiki/MovieClip#tojson)
- [toTransforms](../wiki/MovieClip#totransforms)

## Constructors

### constructor

• **new MovieClip**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`MovieClip`](../wiki/MovieClip), ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"`` \| ``"toTransforms"`` \| ``"toBank"``\>\> |

#### Defined in

[src/lib/movie_clip/movie_clip.ts:66](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L66)

## Properties

### bankIndex

• **bankIndex**: `number` = `0`

Current bank index in SupercellSWF.banks.
Can be changed or used if all banks are full.

#### Defined in

[src/lib/movie_clip/movie_clip.ts:59](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L59)

___

### binds

• **binds**: [`Bind`](../wiki/Bind)[] = `[]`

Objects with id whose indices will be used in frames.
May also have a name or a specific blending method.

#### Defined in

[src/lib/movie_clip/movie_clip.ts:42](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L42)

___

### framerate

• **framerate**: `number` = `0`

Frame per second

#### Defined in

[src/lib/movie_clip/movie_clip.ts:36](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L36)

___

### frames

• **frames**: [`MovieClipFrame`](../wiki/MovieClipFrame)[] = `[]`

List of frames in which objects from binds are transformed.

#### Defined in

[src/lib/movie_clip/movie_clip.ts:47](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L47)

___

### hasBlend

• **hasBlend**: `boolean` = `true`

Indicates whether any bind has a blending method.

**`Deprecated`**

It has not been used in sc files for a very long time.

#### Defined in

[src/lib/movie_clip/movie_clip.ts:64](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L64)

___

### nineSlice

• **nineSlice**: [`Box`](../wiki/Box) = `undefined`

[Scale 9 grid, 9-slice scaling, 9-slicing or 9-patch](https://en.wikipedia.org/wiki/9-slice_scaling)
 is a sprite resizing technique to proportionally scale an image by splitting it in a grid of nine parts.

#### Defined in

[src/lib/movie_clip/movie_clip.ts:53](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L53)

## Methods

### clone

▸ **clone**(): [`MovieClip`](../wiki/MovieClip)

Clones MovieClip object.

#### Returns

[`MovieClip`](../wiki/MovieClip)

Сloned MovieClip

#### Defined in

[src/lib/movie_clip/movie_clip.ts:369](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L369)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClip`](../wiki/MovieClip)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`MovieClip`](../wiki/MovieClip)

#### Defined in

[src/lib/movie_clip/movie_clip.ts:350](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L350)

___

### load

▸ **load**(`tag`, `swf`): [`MovieClip`](../wiki/MovieClip)

Method that loads a MovieClip tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | MovieClip tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`MovieClip`](../wiki/MovieClip)

Current MovieClip instance

#### Defined in

[src/lib/movie_clip/movie_clip.ts:76](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L76)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes MovieClip tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | MovieClip ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF |

#### Returns

`void`

#### Defined in

[src/lib/movie_clip/movie_clip.ts:182](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L182)

___

### toBank

▸ **toBank**(`swf`): [`MovieClip`](../wiki/MovieClip)

Converts all matrix and color objects in frame elements to indexes in transformation banks.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`MovieClip`](../wiki/MovieClip)

Current MovieClip object

#### Defined in

[src/lib/movie_clip/movie_clip.ts:274](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L274)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `bankIndex` | `number` |
| `binds` | [`Bind`](../wiki/Bind)[] |
| `framerate` | `number` |
| `frames` | [`MovieClipFrame`](../wiki/MovieClipFrame)[] |
| `hasBlend` | `boolean` |
| `nineSlice` | [`Box`](../wiki/Box) |

#### Defined in

[src/lib/movie_clip/movie_clip.ts:339](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L339)

___

### toTransforms

▸ **toTransforms**(`swf`): [`MovieClip`](../wiki/MovieClip)

Converts indices of matrices and colors in frame elements into objects.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`MovieClip`](../wiki/MovieClip)

Current MovieClip object

#### Defined in

[src/lib/movie_clip/movie_clip.ts:256](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/movie_clip.ts#L256)
