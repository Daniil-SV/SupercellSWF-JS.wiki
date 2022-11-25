# Class: TransformBank

An object that contains all the transformations for the movie clips.
It is used because maximum number of transformations (uint16 - 65535) is sometimes not enough.

## Table of contents

### Constructors

- [constructor](../wiki/TransformBank#constructor)

### Properties

- [colors](../wiki/TransformBank#colors)
- [matrices](../wiki/TransformBank#matrices)

### Methods

- [addColor](../wiki/TransformBank#addcolor)
- [addMatrix](../wiki/TransformBank#addmatrix)
- [canStoreTransforms](../wiki/TransformBank#canstoretransforms)
- [cleanup](../wiki/TransformBank#cleanup)
- [clone](../wiki/TransformBank#clone)
- [fromJSON](../wiki/TransformBank#fromjson)
- [load](../wiki/TransformBank#load)
- [save](../wiki/TransformBank#save)

## Constructors

### constructor

• **new TransformBank**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`TransformBank`](../wiki/TransformBank), ``"load"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"`` \| ``"addMatrix"`` \| ``"addColor"`` \| ``"canStoreTransforms"`` \| ``"cleanup"``\>\> |

#### Defined in

[src/lib/transforms/bank.ts:27](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L27)

## Properties

### colors

• **colors**: [`Color`](../wiki/Color)[] = `[]`

Array with color transforms that bank has

#### Defined in

[src/lib/transforms/bank.ts:25](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L25)

___

### matrices

• **matrices**: [`Matrix`](../wiki/Matrix)[] = `[]`

Array with matrices that bank has

#### Defined in

[src/lib/transforms/bank.ts:20](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L20)

## Methods

### addColor

▸ **addColor**(`color`): `number`

Adds a color transform to bank and returns its index in color array

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `color` | [`Color`](../wiki/Color) | Color instance |

#### Returns

`number`

Color index. Returns undefined if color cannot be placed here

#### Defined in

[src/lib/transforms/bank.ts:93](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L93)

___

### addMatrix

▸ **addMatrix**(`matrix`): `number`

Adds a matrix to bank and returns its index in matrix array

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `matrix` | [`Matrix`](../wiki/Matrix) | Matrix instance |

#### Returns

`number`

Matrix index. Returns undefined if matrix cannot be placed here

#### Defined in

[src/lib/transforms/bank.ts:72](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L72)

___

### canStoreTransforms

▸ **canStoreTransforms**(`matrices?`, `colors?`): `boolean`

Determines whether a list of transformations can fit into a bank.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `matrices` | [`Matrix`](../wiki/Matrix)[] | `[]` | Matrices array |
| `colors` | [`Color`](../wiki/Color)[] | `[]` | Colors array |

#### Returns

`boolean`

#### Defined in

[src/lib/transforms/bank.ts:115](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L115)

___

### cleanup

▸ **cleanup**(`swf`): [`TransformBank`](../wiki/TransformBank)

#### Parameters

| Name | Type |
| :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) |

#### Returns

[`TransformBank`](../wiki/TransformBank)

#### Defined in

[src/lib/transforms/bank.ts:149](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L149)

___

### clone

▸ **clone**(): [`TransformBank`](../wiki/TransformBank)

Clones Bank object.

#### Returns

[`TransformBank`](../wiki/TransformBank)

Сloned Bank

#### Defined in

[src/lib/transforms/bank.ts:228](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L228)

___

### fromJSON

▸ **fromJSON**(`data`): [`TransformBank`](../wiki/TransformBank)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`TransformBank`](../wiki/TransformBank)

#### Defined in

[src/lib/transforms/bank.ts:206](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L206)

___

### load

▸ **load**(`swf`): [`TransformBank`](../wiki/TransformBank)

Method that loads a Bank tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

[`TransformBank`](../wiki/TransformBank)

Current TransformBank instance

#### Defined in

[src/lib/transforms/bank.ts:36](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L36)

___

### save

▸ **save**(`swf`, `asTag?`): `void`

Method that writes Bank tag to buffer.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | `undefined` | SupercellSWF instance |
| `asTag` | `boolean` | `false` | Indicates whether bank should be written as a tag |

#### Returns

`void`

#### Defined in

[src/lib/transforms/bank.ts:53](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/bank.ts#L53)
