# Class: Texture

Texture (or sprite sheet) which is used in sc file for [ShapeDrawCommand](../wiki/ShapeDrawCommand)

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

[src/lib/texture/texture.ts:155](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L155)

## Properties

### downscaling

• **downscaling**: `boolean` = `true`

Allows you to use mipmaps on texture

#### Defined in

[src/lib/texture/texture.ts:95](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L95)

___

### image

• **image**: `Image`

Texture image

#### Defined in

[src/lib/texture/texture.ts:100](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L100)

___

### linear

• **linear**: `boolean` = `true`

If enabled, writes a pixel linearly. Otherwise, it uses a special pixel blocking system.

#### Defined in

[src/lib/texture/texture.ts:90](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L90)

___

### magFilter

• **magFilter**: [`FILTERS`](../wiki/FILTERS) = `FILTERS.GL_LINEAR`

[Mag filter](https://gdbooks.gitbooks.io/legacyopengl/content/Chapter7/MinMag.html);

#### Defined in

[src/lib/texture/texture.ts:80](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L80)

___

### minFilter

• **minFilter**: [`FILTERS`](../wiki/FILTERS) = `FILTERS.GL_NEAREST`

[Min filter](https://gdbooks.gitbooks.io/legacyopengl/content/Chapter7/MinMag.html);

#### Defined in

[src/lib/texture/texture.ts:85](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L85)

___

### pixelFormat

• **pixelFormat**: `string` = `'GL_RGBA8'`

[Texture pixel type](https://www.khronos.org/opengl/wiki/Image_Format)

#### Defined in

[src/lib/texture/texture.ts:75](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L75)

## Accessors

### channels

• `get` **channels**(): `number`

#### Returns

`number`

#### Defined in

[src/lib/texture/texture.ts:102](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L102)

• `set` **channels**(`count`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |

#### Returns

`void`

#### Defined in

[src/lib/texture/texture.ts:105](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L105)

___

### height

• `get` **height**(): `number`

Texture image width

#### Returns

`number`

#### Defined in

[src/lib/texture/texture.ts:148](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L148)

• `set` **height**(`newHeigth`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newHeigth` | `number` |

#### Returns

`void`

#### Defined in

[src/lib/texture/texture.ts:151](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L151)

___

### width

• `get` **width**(): `number`

Texture image width

#### Returns

`number`

#### Defined in

[src/lib/texture/texture.ts:138](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L138)

• `set` **width**(`newWidth`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newWidth` | `number` |

#### Returns

`void`

#### Defined in

[src/lib/texture/texture.ts:141](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L141)

## Methods

### clone

▸ **clone**(): [`Texture`](../wiki/Texture)

Clones Texture object.

#### Returns

[`Texture`](../wiki/Texture)

Сloned Texture

#### Defined in

[src/lib/texture/texture.ts:360](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L360)

___

### fromJSON

▸ **fromJSON**(`data`): [`Texture`](../wiki/Texture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Texture`](../wiki/Texture)

#### Defined in

[src/lib/texture/texture.ts:345](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L345)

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

[src/lib/texture/texture.ts:166](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L166)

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

[src/lib/texture/texture.ts:247](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L247)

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

[src/lib/texture/texture.ts:333](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/texture/texture.ts#L333)
