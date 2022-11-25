# Class: Color

An object that is used to transform the object's color properties in  MovieClipFrame

## Table of contents

### Constructors

- [constructor](../wiki/Color#constructor)

### Properties

- [A\_add](../wiki/Color#a_add)
- [A\_mul](../wiki/Color#a_mul)
- [B\_add](../wiki/Color#b_add)
- [B\_mul](../wiki/Color#b_mul)
- [G\_add](../wiki/Color#g_add)
- [G\_mul](../wiki/Color#g_mul)
- [R\_add](../wiki/Color#r_add)
- [R\_mul](../wiki/Color#r_mul)

### Methods

- [clone](../wiki/Color#clone)
- [fromJSON](../wiki/Color#fromjson)
- [load](../wiki/Color#load)
- [save](../wiki/Color#save)
- [toJSON](../wiki/Color#tojson)

## Constructors

### constructor

• **new Color**(`options?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | `Partial`<`Omit`<[`Color`](../wiki/Color), ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"``\>\> | Initial values |

#### Defined in

[src/lib/transforms/color.ts:53](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L53)

## Properties

### A\_add

• **A\_add**: `number` = `0.0`

Alpha addition

#### Defined in

[src/lib/transforms/color.ts:13](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L13)

___

### A\_mul

• **A\_mul**: `number` = `1.0`

Alpha multiply

#### Defined in

[src/lib/transforms/color.ts:33](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L33)

___

### B\_add

• **B\_add**: `number` = `0.0`

Blue addition

#### Defined in

[src/lib/transforms/color.ts:28](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L28)

___

### B\_mul

• **B\_mul**: `number` = `1.0`

Blue multiply

#### Defined in

[src/lib/transforms/color.ts:48](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L48)

___

### G\_add

• **G\_add**: `number` = `0.0`

Green addition

#### Defined in

[src/lib/transforms/color.ts:23](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L23)

___

### G\_mul

• **G\_mul**: `number` = `1.0`

Green multiply

#### Defined in

[src/lib/transforms/color.ts:43](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L43)

___

### R\_add

• **R\_add**: `number` = `0.0`

Red addition

#### Defined in

[src/lib/transforms/color.ts:18](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L18)

___

### R\_mul

• **R\_mul**: `number` = `1.0`

Red multiply

#### Defined in

[src/lib/transforms/color.ts:38](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L38)

## Methods

### clone

▸ **clone**(): [`Color`](../wiki/Color)

Clones Color object.

#### Returns

[`Color`](../wiki/Color)

Сloned Color

#### Defined in

[src/lib/transforms/color.ts:137](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L137)

___

### fromJSON

▸ **fromJSON**(`data`): [`Color`](../wiki/Color)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Color`](../wiki/Color)

#### Defined in

[src/lib/transforms/color.ts:113](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L113)

___

### load

▸ **load**(`tag`, `swf`): [`Color`](../wiki/Color)

Method that loads a Color transform tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | - |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

[`Color`](../wiki/Color)

Current Color instance

#### Defined in

[src/lib/transforms/color.ts:62](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L62)

___

### save

▸ **save**(`swf`): `void`

Method that writes Color transform tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`void`

#### Defined in

[src/lib/transforms/color.ts:79](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L79)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `Add` | `number`[] |
| `Mul` | `number`[] |

#### Defined in

[src/lib/transforms/color.ts:97](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/transforms/color.ts#L97)
