# Class: Texture

Texture (or sprite sheet) which is used in sc file for ShapeDrawCommand.

**`Example`**

```ts
// Initializing Texture Object
let atlas = await Image.load("example.png");
let texture = new Texture({
		pixelFormat = CHANNEL_FORMATS["RGBA"][1], // "RGBA4"
		magFilter = FILTERS.GL_NEAREST,
		minFilter = FILTERS.GL_NEAREST, //Turn off pixel smoothing. Maybe.
		linear: true,
		downscaling: true,
		image: atlas
});
```

## Table of contents

### Constructors

- [constructor](../wiki/Texture#constructor)

### Properties

- [downscaling](../wiki/Texture#downscaling)
- [image](../wiki/Texture#image)
- [linear](../wiki/Texture#linear)
- [magFilter](../wiki/Texture#magfilter)
- [minFilter](../wiki/Texture#minfilter)
- [pixelFormat](../wiki/Texture#pixelformat)

### Accessors

- [channels](../wiki/Texture#channels)
- [height](../wiki/Texture#height)
- [width](../wiki/Texture#width)

### Methods

- [clone](../wiki/Texture#clone)
- [fromJSON](../wiki/Texture#fromjson)
- [load](../wiki/Texture#load)
- [save](../wiki/Texture#save)
- [toJSON](../wiki/Texture#tojson)

## Constructors

### constructor

• **new Texture**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<[`Texture`](../wiki/Texture)\> |

#### Defined in

[lib/texture/index.ts:173](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L173)

## Properties

### downscaling

• **downscaling**: `boolean` = `true`

Allows you to use mipmaps on texture.

#### Defined in

[lib/texture/index.ts:110](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L110)

___

### image

• **image**: `Image`

Texture image.

#### Defined in

[lib/texture/index.ts:115](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L115)

___

### linear

• **linear**: `boolean` = `true`

If enabled, writes a pixel linearly. Otherwise, it uses a special pixel blocking system.

#### Defined in

[lib/texture/index.ts:105](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L105)

___

### magFilter

• **magFilter**: [`FILTERS`](../wiki/FILTERS) = `FILTERS.GL_LINEAR`

[Mag filter](https://gdbooks.gitbooks.io/legacyopengl/content/Chapter7/MinMag.html).

#### Defined in

[lib/texture/index.ts:95](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L95)

___

### minFilter

• **minFilter**: [`FILTERS`](../wiki/FILTERS) = `FILTERS.GL_NEAREST`

[Min filter](https://gdbooks.gitbooks.io/legacyopengl/content/Chapter7/MinMag.html).

#### Defined in

[lib/texture/index.ts:100](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L100)

___

### pixelFormat

• **pixelFormat**: `string` = `'GL_RGBA8'`

[Texture pixel type](https://www.khronos.org/opengl/wiki/Image_Format).

#### Defined in

[lib/texture/index.ts:90](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L90)

## Accessors

### channels

• `get` **channels**(): `number`

Texture channels count.

#### Returns

`number`

#### Defined in

[lib/texture/index.ts:120](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L120)

• `set` **channels**(`count`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |

#### Returns

`void`

#### Defined in

[lib/texture/index.ts:123](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L123)

___

### height

• `get` **height**(): `number`

Texture image height.

#### Returns

`number`

#### Defined in

[lib/texture/index.ts:166](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L166)

• `set` **height**(`newHeigth`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newHeigth` | `number` |

#### Returns

`void`

#### Defined in

[lib/texture/index.ts:169](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L169)

___

### width

• `get` **width**(): `number`

Texture image width.

#### Returns

`number`

#### Defined in

[lib/texture/index.ts:156](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L156)

• `set` **width**(`newWidth`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newWidth` | `number` |

#### Returns

`void`

#### Defined in

[lib/texture/index.ts:159](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L159)

## Methods

### clone

▸ **clone**(): [`Texture`](../wiki/Texture)

Clones Texture object.

#### Returns

[`Texture`](../wiki/Texture)

Сloned Texture

#### Defined in

[lib/texture/index.ts:360](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L360)

___

### fromJSON

▸ **fromJSON**(`data`): [`Texture`](../wiki/Texture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`Texture`](../wiki/Texture)

#### Defined in

[lib/texture/index.ts:383](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L383)

___

### load

▸ **load**(`tag`, `swf`, `hasData`): [`Texture`](../wiki/Texture)

Method that loads a Texture tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | Texture tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |
| `hasData` | `boolean` | Indicates whether the tag has pixel information |

#### Returns

[`Texture`](../wiki/Texture)

Current Texture instance

#### Defined in

[lib/texture/index.ts:186](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L186)

___

### save

▸ **save**(`swf`, `hasData`, `isLowres?`): `void`

Method that writes Texture tag to buffer.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | `undefined` | SupercellSWF instance |
| `hasData` | `boolean` | `undefined` | Indicates whether the tag has pixel information |
| `isLowres` | `boolean` | `false` | If enabled, writes 2 times less texture |

#### Returns

`void`

#### Defined in

[lib/texture/index.ts:269](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L269)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `downscaling` | `boolean` |
| `height` | `number` |
| `linear` | `boolean` |
| `magFilter` | `string` |
| `minFilter` | `string` |
| `pixelFormat` | `string` |
| `width` | `number` |

#### Defined in

[lib/texture/index.ts:371](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/texture/index.ts#L371)
