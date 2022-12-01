# Class: MovieClip

Objects with animation that user can always see.
For transformation, it can use all objects that have IDs, including objects similar to itself.
Also has ID.

**`Example`**

```ts
// Creating an MovieClip object with 2 frames.
let movieclip = new MovieClip({
		frameRate: 30,
		binds: [
			{id: 0, name: 'MyFirstBind'},
			{id: 1, name: 'MySecondBind'}
		],
		frames: [
			new MovieClipFrame({name: 'FirstFrame', elements: [{bind: 0}]}),
			new MovieClipFrame({name: 'SecondFrame', elements: [{bind: 1}]})
		]
});
```

## Table of contents

### Constructors

- [constructor](../wiki/MovieClip#constructor)

### Properties

- [bankIndex](../wiki/MovieClip#bankindex)
- [binds](../wiki/MovieClip#binds)
- [frameRate](../wiki/MovieClip#framerate)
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
| `options?` | `Partial`<`Omit`<[`MovieClip`](../wiki/MovieClip), ``"load"`` \| ``"save"`` \| ``"clone"`` \| ``"toJSON"`` \| ``"fromJSON"`` \| ``"toTransforms"`` \| ``"toBank"``\>\> |

#### Defined in

[lib/movie_clip/index.ts:80](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L80)

## Properties

### bankIndex

• **bankIndex**: `number` = `0`

Current bank index in SupercellSWF.banks.
Can be changed or used if all banks are full.

#### Defined in

[lib/movie_clip/index.ts:73](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L73)

___

### binds

• **binds**: [`Bind`](../wiki/Bind)[] = `[]`

Objects with id whose indices will be used in frames.
May also have a name or a specific blending method.

#### Defined in

[lib/movie_clip/index.ts:56](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L56)

___

### frameRate

• **frameRate**: `number` = `0`

Frame per second.

#### Defined in

[lib/movie_clip/index.ts:50](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L50)

___

### frames

• **frames**: [`MovieClipFrame`](../wiki/MovieClipFrame)[] = `[]`

List of frames in which objects from binds are transformed.

#### Defined in

[lib/movie_clip/index.ts:61](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L61)

___

### hasBlend

• **hasBlend**: `boolean` = `true`

Indicates whether any bind has a blending method.

**`Deprecated`**

It has not been used in sc files for a very long time.

#### Defined in

[lib/movie_clip/index.ts:78](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L78)

___

### nineSlice

• **nineSlice**: [`Rectangle`](../wiki/Rectangle) = `undefined`

[Scale 9 grid, 9-slice scaling, 9-slicing or 9-patch](https://en.wikipedia.org/wiki/9-slice_scaling)
 is a sprite resizing technique to proportionally scale an image by splitting it in a grid of nine parts.

#### Defined in

[lib/movie_clip/index.ts:67](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L67)

## Methods

### clone

▸ **clone**(): [`MovieClip`](../wiki/MovieClip)

Clones MovieClip object.

#### Returns

[`MovieClip`](../wiki/MovieClip)

Сloned MovieClip

#### Defined in

[lib/movie_clip/index.ts:363](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L363)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClip`](../wiki/MovieClip)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`MovieClip`](../wiki/MovieClip)

#### Defined in

[lib/movie_clip/index.ts:389](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L389)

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

[lib/movie_clip/index.ts:92](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L92)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes MovieClip tag to SWF buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | MovieClip ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF |

#### Returns

`void`

#### Defined in

[lib/movie_clip/index.ts:198](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L198)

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

[lib/movie_clip/index.ts:293](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L293)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `bankIndex` | `number` |
| `binds` | [`Bind`](../wiki/Bind)[] |
| `frameRate` | `number` |
| `frames` | [`MovieClipFrame`](../wiki/MovieClipFrame)[] |
| `hasBlend` | `boolean` |
| `nineSlice` | [`Rectangle`](../wiki/Rectangle) |

#### Defined in

[lib/movie_clip/index.ts:378](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L378)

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

[lib/movie_clip/index.ts:273](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/index.ts#L273)
