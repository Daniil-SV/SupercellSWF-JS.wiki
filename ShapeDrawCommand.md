# Class: ShapeDrawCommand

Graphic object or 2D mesh. Uses textures to "cut" sprite and use it in Shape.
For example go to Shape class.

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
| `options?` | `Partial`<`Omit`<[`ShapeDrawCommand`](../wiki/ShapeDrawCommand), ``"normalize"`` \| ``"load"`` \| ``"save"`` \| ``"clone"`` \| ``"toJSON"`` \| ``"fromJSON"`` \| ``"denormalize"`` \| ``"getImage"``\>\> |

#### Defined in

[lib/shape/ShapeDrawCommand.ts:43](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L43)

## Properties

### maxRects

• **maxRects**: `boolean` = `false`

It is still not very clear why this boolean is needed,
 most likely it is to specify "MaxRects" sprite packing method

#### Defined in

[lib/shape/ShapeDrawCommand.ts:36](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L36)

___

### normalized

• **normalized**: `boolean` = `false`

Shows if UV is normalized.

#### Defined in

[lib/shape/ShapeDrawCommand.ts:41](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L41)

___

### textureIndex

• **textureIndex**: `number` = `0`

Texture index in SupercellSWF.textures.

#### Defined in

[lib/shape/ShapeDrawCommand.ts:17](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L17)

___

### uvCoords

• **uvCoords**: [`Points`](../wiki/Exports#points) = `[]`

[UV](https://en.wikipedia.org/wiki/UV_mapping) texture coordinates.
 Please note, they can be normalized, and to get points on texture, you may need to use "denormalize" method.
 Must contain at least 3 point.

#### Defined in

[lib/shape/ShapeDrawCommand.ts:30](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L30)

___

### xyCoords

• **xyCoords**: [`Points`](../wiki/Exports#points) = `[]`

Coordinates for view from the game.
Must contain at least 3 point.

#### Defined in

[lib/shape/ShapeDrawCommand.ts:23](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L23)

## Methods

### clone

▸ **clone**(): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Clones ShapeDrawCommand object.

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Сloned ShapeDrawCommand

#### Defined in

[lib/shape/ShapeDrawCommand.ts:410](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L410)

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

[lib/shape/ShapeDrawCommand.ts:306](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L306)

___

### fromJSON

▸ **fromJSON**(`data`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

#### Defined in

[lib/shape/ShapeDrawCommand.ts:430](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L430)

___

### getImage

▸ **getImage**(`swf`, `useNearest?`): `Image`

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | `undefined` | SupercellSWF instance |
| `useNearest` | `boolean` | `false` | Whether to use nearest angle. Making better looking sprites |

#### Returns

`Image`

Returns Image-js instance

#### Defined in

[lib/shape/ShapeDrawCommand.ts:325](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L325)

___

### load

▸ **load**(`tag`, `swf`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Method that loads a DrawCommand tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | ShapeDrawCommand tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Current ShapeDrawCommand instance

#### Defined in

[lib/shape/ShapeDrawCommand.ts:216](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L216)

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

[lib/shape/ShapeDrawCommand.ts:288](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L288)

___

### save

▸ **save**(`buffer`): [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Method that writes DrawCommand tag to Shape buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | ScBuffer instance |

#### Returns

[`ShapeDrawCommand`](../wiki/ShapeDrawCommand)

Current ShapeDrawCommand instance

#### Defined in

[lib/shape/ShapeDrawCommand.ts:256](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L256)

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

[lib/shape/ShapeDrawCommand.ts:420](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L420)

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

[lib/shape/ShapeDrawCommand.ts:163](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L163)

___

### getBoundingBox

▸ `Static` **getBoundingBox**(`coords`): [`number`, `number`, `number`, `number`]

Calculates a bounding box for coordinates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `coords` | [`Points`](../wiki/Exports#points) | coordinates from which you need to get box |

#### Returns

[`number`, `number`, `number`, `number`]

List with values in format [x, y, width, height]

#### Defined in

[lib/shape/ShapeDrawCommand.ts:105](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L105)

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

[lib/shape/ShapeDrawCommand.ts:56](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/ShapeDrawCommand.ts#L56)
