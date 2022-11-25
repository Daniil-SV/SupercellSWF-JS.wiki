# Class: TextField

## Table of contents

### Constructors

- [constructor](../wiki/TextField#constructor)

### Properties

- [bold](../wiki/TextField#bold)
- [bottomCorner](../wiki/TextField#bottomcorner)
- [c1](../wiki/TextField#c1)
- [c2](../wiki/TextField#c2)
- [flag1](../wiki/TextField#flag1)
- [flag2](../wiki/TextField#flag2)
- [flag3](../wiki/TextField#flag3)
- [fontAlign](../wiki/TextField#fontalign)
- [fontColor](../wiki/TextField#fontcolor)
- [fontName](../wiki/TextField#fontname)
- [fontSize](../wiki/TextField#fontsize)
- [italic](../wiki/TextField#italic)
- [leftCorner](../wiki/TextField#leftcorner)
- [multiline](../wiki/TextField#multiline)
- [outline](../wiki/TextField#outline)
- [outlineColor](../wiki/TextField#outlinecolor)
- [rightCorner](../wiki/TextField#rightcorner)
- [text](../wiki/TextField#text)
- [topCorner](../wiki/TextField#topcorner)

### Methods

- [clone](../wiki/TextField#clone)
- [fromJSON](../wiki/TextField#fromjson)
- [load](../wiki/TextField#load)
- [save](../wiki/TextField#save)

## Constructors

### constructor

• **new TextField**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`TextField`](../wiki/TextField), ``"load"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"``\>\> |

#### Defined in

[src/lib/textfield.ts:83](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L83)

## Properties

### bold

• **bold**: `boolean` = `false`

Use bold font type

#### Defined in

[src/lib/textfield.ts:34](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L34)

___

### bottomCorner

• **bottomCorner**: `number` = `0`

Bottom corner position

#### Defined in

[src/lib/textfield.ts:69](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L69)

___

### c1

• **c1**: `number` = `undefined`

#### Defined in

[src/lib/textfield.ts:80](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L80)

___

### c2

• **c2**: `number` = `undefined`

#### Defined in

[src/lib/textfield.ts:81](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L81)

___

### flag1

• **flag1**: `boolean` = `undefined`

#### Defined in

[src/lib/textfield.ts:76](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L76)

___

### flag2

• **flag2**: `boolean` = `undefined`

#### Defined in

[src/lib/textfield.ts:77](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L77)

___

### flag3

• **flag3**: `boolean` = `undefined`

#### Defined in

[src/lib/textfield.ts:78](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L78)

___

### fontAlign

• **fontAlign**: `number` = `0`

Something like text centering, still not clear

#### Defined in

[src/lib/textfield.ts:29](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L29)

___

### fontColor

• **fontColor**: `number`[]

RGBA font color

#### Defined in

[src/lib/textfield.ts:14](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L14)

___

### fontName

• **fontName**: `string` = `undefined`

Name of font. Fonts are used from "fonts" folder or from system fonts

#### Defined in

[src/lib/textfield.ts:9](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L9)

___

### fontSize

• **fontSize**: `number` = `0`

Font size

#### Defined in

[src/lib/textfield.ts:24](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L24)

___

### italic

• **italic**: `boolean` = `false`

Use italic font type

#### Defined in

[src/lib/textfield.ts:39](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L39)

___

### leftCorner

• **leftCorner**: `number` = `0`

Left corner position

#### Defined in

[src/lib/textfield.ts:54](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L54)

___

### multiline

• **multiline**: `boolean` = `false`

Enables ability to make many lines in TextField object

#### Defined in

[src/lib/textfield.ts:44](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L44)

___

### outline

• **outline**: `boolean` = `false`

Enables text stroke

#### Defined in

[src/lib/textfield.ts:49](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L49)

___

### outlineColor

• **outlineColor**: `number`[]

RGBA outline color

#### Defined in

[src/lib/textfield.ts:19](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L19)

___

### rightCorner

• **rightCorner**: `number` = `0`

Right corner position

#### Defined in

[src/lib/textfield.ts:64](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L64)

___

### text

• **text**: `string` = `undefined`

Placeholer text

#### Defined in

[src/lib/textfield.ts:74](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L74)

___

### topCorner

• **topCorner**: `number` = `0`

Top corner position

#### Defined in

[src/lib/textfield.ts:59](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L59)

## Methods

### clone

▸ **clone**(): [`TextField`](../wiki/TextField)

#### Returns

[`TextField`](../wiki/TextField)

#### Defined in

[src/lib/textfield.ts:256](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L256)

___

### fromJSON

▸ **fromJSON**(`data`): [`TextField`](../wiki/TextField)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`TextField`](../wiki/TextField)

#### Defined in

[src/lib/textfield.ts:155](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L155)

___

### load

▸ **load**(`tag`, `swf`): [`TextField`](../wiki/TextField)

Method that loads a TextField tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | TextField tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

[`TextField`](../wiki/TextField)

Current TextField instance

#### Defined in

[src/lib/textfield.ts:93](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L93)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes TextField tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | TextField ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`void`

#### Defined in

[src/lib/textfield.ts:183](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/textfield.ts#L183)
