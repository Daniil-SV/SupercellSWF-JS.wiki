# Class: MovieClipFrame

Frame of MovieClip that is needed to transform objects on user screen.

**`Example`**

```ts
// Create a frame named "Frame" that contains first Bind from Movieclip.binds without color transform.
// Matrix contains index of matrix in swf.banks[MovieClip.bankIndex].matrices.
let frame = new MovieClipFrame({
		name: 'Frame',
		elements: [{bind: 0, matrix: 0, color: undefined}]
});
// Cases for which you need to use MovieClip.toBank method.
let frame = new MovieClipFrame({
		name: 'Frame',
		elements: [{
	 		bind: 0,
	 		matrix: new Matrix({tx: 10}) //OR [1, 0, 0, 1, 10, 0] ,
	 		color: undefined
		}]
});
```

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
| `options?` | `Partial`<`Omit`<[`MovieClipFrame`](../wiki/MovieClipFrame), ``"load"`` \| ``"save"`` \| ``"clone"`` \| ``"toJSON"`` \| ``"fromJSON"``\>\> |

#### Defined in

[lib/movie_clip/frame.ts:37](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L37)

## Properties

### elements

• **elements**: [`FrameElement`](../wiki/FrameElement)[] = `[]`

List of objects that will be shown in the frame
(Note the order works like layers but in reverse order).

#### Defined in

[lib/movie_clip/frame.ts:35](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L35)

___

### name

• **name**: `string` = `undefined`

Name of frame object.

#### Defined in

[lib/movie_clip/frame.ts:29](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L29)

## Methods

### clone

▸ **clone**(): [`MovieClipFrame`](../wiki/MovieClipFrame)

Clones MovieClipFrame object.

#### Returns

[`MovieClipFrame`](../wiki/MovieClipFrame)

Cloned MovieClipFrame

#### Defined in

[lib/movie_clip/frame.ts:76](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L76)

___

### fromJSON

▸ **fromJSON**(`data`): [`MovieClipFrame`](../wiki/MovieClipFrame)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

[`MovieClipFrame`](../wiki/MovieClipFrame)

#### Defined in

[lib/movie_clip/frame.ts:92](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L92)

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

[lib/movie_clip/frame.ts:49](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L49)

___

### save

▸ **save**(`buffer`): `void`

Method that writes Frame tag to MovieClip buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | ScBuffer instance |

#### Returns

`void`

#### Defined in

[lib/movie_clip/frame.ts:61](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L61)

___

### toJSON

▸ **toJSON**(): [`JSONObject`](../wiki/JSONObject)

#### Returns

[`JSONObject`](../wiki/JSONObject)

#### Defined in

[lib/movie_clip/frame.ts:85](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/frame.ts#L85)
