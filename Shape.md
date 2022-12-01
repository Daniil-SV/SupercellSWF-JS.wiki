# Class: Shape

Container for graphic objects. Has an ID for use in MovieClip.

**`Example`**

```ts
// Initializing a shape with one bitmap
let shape = new Shape({bitmaps: [
		new ShapeDrawCommand({
			textureIndex: 0,
			normalized: true,	//OR : false, and UV: [[0, 0], [128, 0], [128, 128], [0, 128]] // Points on "texture" (Imagine that it is 128x128)
			uvCoords: [[0, 0], [65535, 0], [65535, 65535], [0, 65535]]
			xyCoords: [[0, 0], [512, 0], [512, 512], [0, 512]]
		})
	]});
```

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

[lib/shape/index.ts:27](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L27)

## Properties

### bitmaps

• **bitmaps**: [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)[] = `[]`

List of ShapeDrawCommand objects (aka bitmaps).

#### Defined in

[lib/shape/index.ts:25](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L25)

## Methods

### clone

▸ **clone**(): [`Shape`](../wiki/Shape)

Clones Shape object.

#### Returns

[`Shape`](../wiki/Shape)

Сloned Shape

#### Defined in

[lib/shape/index.ts:118](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L118)

___

### fromJSON

▸ **fromJSON**(`data`): [`Shape`](../wiki/Shape)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`Shape`](../wiki/Shape)

#### Defined in

[lib/shape/index.ts:130](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L130)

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

[lib/shape/index.ts:39](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L39)

___

### save

▸ **save**(`id`, `swf`): `void`

Method that writes Shape tag to SWF buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | Shape ID |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF object |

#### Returns

`void`

#### Defined in

[lib/shape/index.ts:88](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L88)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `bitmaps` | [`ShapeDrawCommand`](../wiki/ShapeDrawCommand)[] |

#### Defined in

[lib/shape/index.ts:124](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/shape/index.ts#L124)
