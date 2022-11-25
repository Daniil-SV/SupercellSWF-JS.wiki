# Class: Matrix

An object that can change size, shape, and position of an object in a MovieClipFrame

## Table of contents

### Constructors

- [constructor](../wiki/Matrix#constructor)

### Properties

- [a](../wiki/Matrix#a)
- [b](../wiki/Matrix#b)
- [c](../wiki/Matrix#c)
- [d](../wiki/Matrix#d)
- [detailed](../wiki/Matrix#detailed)
- [tx](../wiki/Matrix#tx)
- [ty](../wiki/Matrix#ty)

### Methods

- [clone](../wiki/Matrix#clone)
- [estimate](../wiki/Matrix#estimate)
- [fromJSON](../wiki/Matrix#fromjson)
- [getRotationX](../wiki/Matrix#getrotationx)
- [getRotationY](../wiki/Matrix#getrotationy)
- [getScale](../wiki/Matrix#getscale)
- [getScaleX](../wiki/Matrix#getscalex)
- [getScaleY](../wiki/Matrix#getscaley)
- [getTranslation](../wiki/Matrix#gettranslation)
- [load](../wiki/Matrix#load)
- [rotateX](../wiki/Matrix#rotatex)
- [rotateY](../wiki/Matrix#rotatey)
- [save](../wiki/Matrix#save)
- [scale](../wiki/Matrix#scale)
- [scaleX](../wiki/Matrix#scalex)
- [scaleY](../wiki/Matrix#scaley)
- [toJSON](../wiki/Matrix#tojson)
- [transform](../wiki/Matrix#transform)

## Constructors

### constructor

• **new Matrix**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`Matrix`](../wiki/Matrix), ``"scale"`` \| ``"transform"`` \| ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"`` \| ``"getRotationX"`` \| ``"rotateX"`` \| ``"getRotationY"`` \| ``"rotateY"`` \| ``"getScaleX"`` \| ``"scaleX"`` \| ``"getScaleY"`` \| ``"scaleY"`` \| ``"getScale"`` \| ``"getTranslation"`` \| ``"estimate"``\>\> |

#### Defined in

[src/lib/transforms/matrix.ts:45](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L45)

## Properties

### a

• **a**: `number` = `1.0`

Scale X

#### Defined in

[src/lib/transforms/matrix.ts:13](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L13)

___

### b

• **b**: `number` = `0.0`

Skew X

#### Defined in

[src/lib/transforms/matrix.ts:18](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L18)

___

### c

• **c**: `number` = `0.0`

Skew Y

#### Defined in

[src/lib/transforms/matrix.ts:23](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L23)

___

### d

• **d**: `number` = `1.0`

Scale Y

#### Defined in

[src/lib/transforms/matrix.ts:28](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L28)

___

### detailed

• **detailed**: `boolean`

When enabled, uses a smaller divisor so matrix becomes more accurate.

#### Defined in

[src/lib/transforms/matrix.ts:43](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L43)

___

### tx

• **tx**: `number` = `0.0`

Translation X

#### Defined in

[src/lib/transforms/matrix.ts:33](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L33)

___

### ty

• **ty**: `number` = `0.0`

Translation Y

#### Defined in

[src/lib/transforms/matrix.ts:38](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L38)

## Methods

### clone

▸ **clone**(): [`Matrix`](../wiki/Matrix)

Clones a matrix

#### Returns

[`Matrix`](../wiki/Matrix)

Matrix clone

#### Defined in

[src/lib/transforms/matrix.ts:360](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L360)

___

### estimate

▸ **estimate**(`from`, `to`): [`Matrix`](../wiki/Matrix)

Finds transformation between two sets of points

**`Author`**

taken from "affine6p": Masahiro Yoshimoto

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `from` | [`Points`](../wiki/Exports#points) | Points from which transformation will be searched |
| `to` | [`Points`](../wiki/Exports#points) | Points for which transformation will be searched |

#### Returns

[`Matrix`](../wiki/Matrix)

Matrix with results

#### Defined in

[src/lib/transforms/matrix.ts:223](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L223)

___

### fromJSON

▸ **fromJSON**(`data`): [`Matrix`](../wiki/Matrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Matrix`](../wiki/Matrix)

#### Defined in

[src/lib/transforms/matrix.ts:368](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L368)

___

### getRotationX

▸ **getRotationX**(): `number`

Needed to get rotation on X axis

#### Returns

`number`

Rotation angle in radians

#### Defined in

[src/lib/transforms/matrix.ts:98](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L98)

___

### getRotationY

▸ **getRotationY**(): `number`

Needed to get rotation on Y axis

#### Returns

`number`

Rotation angle in radians

#### Defined in

[src/lib/transforms/matrix.ts:124](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L124)

___

### getScale

▸ **getScale**(): `number`

Needed to get whole scale factor

#### Returns

`number`

Overall scale factor

#### Defined in

[src/lib/transforms/matrix.ts:189](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L189)

___

### getScaleX

▸ **getScaleX**(): `number`

Needed to get scale factor on X-axis

#### Returns

`number`

Scale factor on X-axis

#### Defined in

[src/lib/transforms/matrix.ts:151](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L151)

___

### getScaleY

▸ **getScaleY**(): `number`

Needed to get scale factor on Y-axis

#### Returns

`number`

Scale factor on Y-axis

#### Defined in

[src/lib/transforms/matrix.ts:170](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L170)

___

### getTranslation

▸ **getTranslation**(): [`number`, `number`]

Needed to get translation values

#### Returns

[`number`, `number`]

Translation x, Translation y

#### Defined in

[src/lib/transforms/matrix.ts:212](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L212)

___

### load

▸ **load**(`tag`, `swf`): [`Matrix`](../wiki/Matrix)

Method that loads a Matrix tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | Matrix tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

[`Matrix`](../wiki/Matrix)

Current Matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:55](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L55)

___

### rotateX

▸ **rotateX**(`angle`): [`Matrix`](../wiki/Matrix)

Clockwise rotates matrix by given angle

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `angle` | `number` | Angle in radians |

#### Returns

[`Matrix`](../wiki/Matrix)

Current matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:107](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L107)

___

### rotateY

▸ **rotateY**(`angle`): [`Matrix`](../wiki/Matrix)

Counterclockwise rotates matrix by given angle

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `angle` | `number` | Angle in radians |

#### Returns

[`Matrix`](../wiki/Matrix)

Current matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:134](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L134)

___

### save

▸ **save**(`swf`): `void`

Method that writes Matrix tag to buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`void`

#### Defined in

[src/lib/transforms/matrix.ts:77](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L77)

___

### scale

▸ **scale**(`value`): [`Matrix`](../wiki/Matrix)

Multiplies matrix scale by scale factor

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | Scale factor |

#### Returns

[`Matrix`](../wiki/Matrix)

Current matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:201](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L201)

___

### scaleX

▸ **scaleX**(`value`): [`Matrix`](../wiki/Matrix)

Multiplies scale of matrix around X-axis by given value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | Scale factor |

#### Returns

[`Matrix`](../wiki/Matrix)

Current matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:160](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L160)

___

### scaleY

▸ **scaleY**(`value`): [`Matrix`](../wiki/Matrix)

Multiplies scale of matrix along Y-axis by given value

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | Scale factor |

#### Returns

[`Matrix`](../wiki/Matrix)

Current matrix instance

#### Defined in

[src/lib/transforms/matrix.ts:179](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L179)

___

### toJSON

▸ **toJSON**(): `number`[]

#### Returns

`number`[]

#### Defined in

[src/lib/transforms/matrix.ts:364](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L364)

___

### transform

▸ **transform**(`points`): [`Points`](../wiki/Exports#points)

Transforms a set of points using current matrix

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `points` | [`number`, `number`][] | Points to be transformed |

#### Returns

[`Points`](../wiki/Exports#points)

Transformed points

#### Defined in

[src/lib/transforms/matrix.ts:342](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/matrix.ts#L342)
