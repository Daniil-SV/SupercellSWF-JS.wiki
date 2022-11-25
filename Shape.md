# Class: Shape

Container for graphic objects. Has an ID for use in MovieClip.

## Table of contents

### Constructors

- [constructor](../wiki/Shape#constructor)

### Properties

- [bitmaps](../wiki/Shape#bitmaps)

### Methods

- [clone](../wiki/Shape#clone)
- [fromJSON](../wiki/Shape#fromjson)
- [load](../wiki/Shape#load)
- [save](../wiki/Shape#save)
- [toJSON](../wiki/Shape#tojson)

## Constructors

### constructor

• **new Shape**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<[`Shape`](../wiki/Shape)\> |

#### Defined in

[src/lib/shape/shape.ts:15](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L15)

## Properties

### bitmaps

• **bitmaps**: [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)[] = `[]`

List of ShapeDrawCommand objects (aka bitmaps).

#### Defined in

[src/lib/shape/shape.ts:13](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L13)

## Methods

### clone

▸ **clone**(): [`Shape`](../wiki/Shape)

Clones Shape object.

#### Returns

[`Shape`](../wiki/Shape)

Сloned Shape

#### Defined in

[src/lib/shape/shape.ts:118](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L118)

___

### fromJSON

▸ **fromJSON**(`data`): [`Shape`](../wiki/Shape)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Shape`](../wiki/Shape)

#### Defined in

[src/lib/shape/shape.ts:104](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L104)

___

### load

▸ **load**(`tag`, `swf`): [`Shape`](../wiki/Shape)

Method that loads a Shape tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | Shape tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

[`Shape`](../wiki/Shape)

Current Shape instance

#### Defined in

[src/lib/shape/shape.ts:25](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L25)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes Shape tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Shape ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

`void`

#### Defined in

[src/lib/shape/shape.ts:73](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L73)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `bitmaps` | [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)[] |

#### Defined in

[src/lib/shape/shape.ts:98](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/shape/shape.ts#L98)
