# Class: MovieClipFrame

Frame of MovieClip that is needed to transform objects on user screen.

## Table of contents

### Constructors

- [constructor](../wiki/MovieClipFrame#constructor)

### Properties

- [elements](../wiki/MovieClipFrame#elements)
- [name](../wiki/MovieClipFrame#name)

### Methods

- [clone](../wiki/MovieClipFrame#clone)
- [fromJSON](../wiki/MovieClipFrame#fromjson)
- [load](../wiki/MovieClipFrame#load)
- [save](../wiki/MovieClipFrame#save)
- [toJSON](../wiki/MovieClipFrame#tojson)

## Constructors

### constructor

• **new MovieClipFrame**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`MovieClipFrame`](../wiki/MovieClipFrame), ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"``\>\> |

#### Defined in

[src/lib/movie_clip/frame.ts:20](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L20)

## Properties

### elements

• **elements**: [`FrameElement`](../wiki/FrameElement)[] = `[]`

List of objects that will be shown in the frame
(Note the order works like layers but in reverse order)

#### Defined in

[src/lib/movie_clip/frame.ts:18](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L18)

___

### name

• **name**: `string` = `undefined`

Name of frame object

#### Defined in

[src/lib/movie_clip/frame.ts:12](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L12)

## Methods

### clone

▸ **clone**(): [`MovieClipFrame`](../wiki/MovieClipFrame)

Clones MovieClipFrame object.

#### Returns

[`MovieClipFrame`](../wiki/MovieClipFrame)

Cloned MovieClipFrame

#### Defined in

[src/lib/movie_clip/frame.ts:68](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L68)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClipFrame`](../wiki/MovieClipFrame)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`MovieClipFrame`](../wiki/MovieClipFrame)

#### Defined in

[src/lib/movie_clip/frame.ts:58](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L58)

___

### load

▸ **load**(`tag`, `swf`): `number`

Method that loads a Frame tag from a buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tag` | `number` | Frame tag |
| `swf` | [`SupercellSWF`](../wiki/SupercellSWF) | SupercellSWF instance |

#### Returns

`number`

Number of elements

#### Defined in

[src/lib/movie_clip/frame.ts:30](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L30)

___

### save

▸ **save**(`buffer`): `void`

Method that writes Frame tag to buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | ScBuffer instance |

#### Returns

`void`

#### Defined in

[src/lib/movie_clip/frame.ts:41](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L41)

___

### toJSON

▸ **toJSON**(): `Object`

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `elements` | [`FrameElement`](../wiki/FrameElement)[] |
| `name` | `string` |

#### Defined in

[src/lib/movie_clip/frame.ts:51](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/frame.ts#L51)
