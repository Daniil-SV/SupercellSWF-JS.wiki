# Class: ShapeDrawCommand

Graphic object or 2D mesh. Uses textures to "cut" sprite and use it in Shape

## Table of contents

### Constructors

- [constructor](../wiki/ShapeDrawCommand#constructor)

### Properties

- [maxRects](../wiki/ShapeDrawCommand#maxrects)
- [normalized](../wiki/ShapeDrawCommand#normalized)
- [textureIndex](../wiki/ShapeDrawCommand#textureindex)
- [uvCoords](../wiki/ShapeDrawCommand#uvcoords)
- [xyCoords](../wiki/ShapeDrawCommand#xycoords)

### Methods

- [clone](../wiki/ShapeDrawCommand#clone)
- [denormalize](../wiki/ShapeDrawCommand#denormalize)
- [fromJSON](../wiki/ShapeDrawCommand#fromjson)
- [getImage](../wiki/ShapeDrawCommand#getimage)
- [load](../wiki/ShapeDrawCommand#load)
- [normalize](../wiki/ShapeDrawCommand#normalize)
- [save](../wiki/ShapeDrawCommand#save)
- [toJSON](../wiki/ShapeDrawCommand#tojson)
- [estimate](../wiki/ShapeDrawCommand#estimate)
- [getBoundingBox](../wiki/ShapeDrawCommand#getboundingbox)
- [getNearest](../wiki/ShapeDrawCommand#getnearest)

## Constructors

### constructor

• **new ShapeDrawCommand**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)\> |

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:41](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L41)

## Properties

### maxRects

• **maxRects**: `boolean` = `false`

It is still not very clear why this boolean is needed,
 most likely it is to specify "MaxRects" sprite packing method

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:34](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L34)

___

### normalized

• **normalized**: `boolean` = `false`

Shows if UV is normalized.

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:39](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L39)

___

### textureIndex

• **textureIndex**: `number` = `0`

Texture index in SupercellSWF.textures.

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:15](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L15)

___

### uvCoords

• **uvCoords**: [`Points`](../wiki/Exports#points) = `[]`

[UV](https://en.wikipedia.org/wiki/UV_mapping) texture coordinates.
 Please note, they can be normalized, and to get points on texture, you may need to use "denormalize" method.
 Must contain at least 3 point.

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:28](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L28)

___

### xyCoords

• **xyCoords**: [`Points`](../wiki/Exports#points) = `[]`

Coordinates for view from the game.
Must contain at least 3 point.

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:21](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L21)

## Methods

### clone

▸ **clone**(): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Clones ShapeDrawCommand object.

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Сloned ShapeDrawCommand

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:413](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L413)

___

### denormalize

▸ **denormalize**(`swf`): [`Points`](../wiki/Exports#points)

Denormalizes UV coordinates and turns them into points on texture

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

[`Points`](../wiki/Exports#points)

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:292](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L292)

___

### fromJSON

▸ **fromJSON**(`data`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:400](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L400)

___

### getImage

▸ **getImage**(`swf`, `useNearest?`): `Image`

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | `undefined` | SupercellSWF instance |
| `useNearest` | `boolean` | `false` | Whether to use nearest angle. Making better looking sprites. |

#### Returns

`Image`

Returns Image-js instance

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:310](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L310)

___

### load

▸ **load**(`tag`, `swf`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Method that loads a DrawCommand tag from a buffer.

**`Retur`**

[Draw command](../wiki/ShapeDrawCommand) current instance

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | ShapeDrawCommand tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:206](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L206)

___

### normalize

▸ **normalize**(`swf`): [`Points`](../wiki/Exports#points)

Normalizes UV coordinates and turns them into values from 0 to 65535

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`Points`](../wiki/Exports#points)

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:275](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L275)

___

### save

▸ **save**(`buffer`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Method that writes DrawCommand tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | ScBuffer instance |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Current ShapeDrawCommand instance

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:244](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L244)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `maxRects` | `boolean` |
| `normalized` | `boolean` |
| `textureIndex` | `number` |
| `uvCoords` | [`Points`](../wiki/Exports#points) |
| `xyCoords` | [`Points`](../wiki/Exports#points) |

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:390](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L390)

___

### estimate

▸ `Static` **estimate**(`uv`, `xy`, `useNearest?`): [[`Matrix`](../wiki/Matrix), [`Points`](../wiki/Exports#points), `number`, `boolean`]

Calculates transformation matrix for given points.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `uv` | [`Points`](../wiki/Exports#points) | `undefined` | UV coordinates |
| `xy` | [`Points`](../wiki/Exports#points) | `undefined` | XY coordinates |
| `useNearest` | `boolean` | `false` | If enabled, calculates transformation matrix subtracting this angle |

#### Returns

[[`Matrix`](../wiki/Matrix), [`Points`](../wiki/Exports#points), `number`, `boolean`]

List of values in format
[Transformation Matrix , transformed points at start position for transform, nearest angle, boolean for mirroring]

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:155](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L155)

___

### getBoundingBox

▸ `Static` **getBoundingBox**(`coords`): [`number`, `number`, `number`, `number`]

Calculates a bounding box for coordinates

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `coords` | [`Points`](../wiki/Exports#points) | coordinates from which you need to get box |

#### Returns

[`number`, `number`, `number`, `number`]

List with values in format [x, y, width, height]

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:99](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L99)

___

### getNearest

▸ `Static` **getNearest**(`uv`, `xy`): [`number`, `boolean`]

Calculates nearest angle between DrawCommand coordinates. Custom coordinates can also be specified for special cases.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `uv` | [`Points`](../wiki/Exports#points) | UV coordinates |
| `xy` | [`Points`](../wiki/Exports#points) | XY coordinates |

#### Returns

[`number`, `boolean`]

Returns a list that consists of
 nearest rotation angle and a boolean that determines if sprite should flip along X axis

#### Defined in

[src/lib/shape/ShapeDrawCommand.ts:52](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/ShapeDrawCommand.ts#L52)
