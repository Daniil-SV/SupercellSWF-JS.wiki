# Class: SupercellSWF

Main class that allows you to read and write .sc files.

**`Example`**

```ts
let swf = new SupercellSWF();
swf.load(FilePath);
swf.save(FilePath);
```

## Table of contents

### Constructors

- [constructor](../wiki/SupercellSWF#constructor)

### Properties

- [\_modifiersCount](../wiki/SupercellSWF#_modifierscount)
- [\_movieClipsCount](../wiki/SupercellSWF#_movieclipscount)
- [\_shapeCount](../wiki/SupercellSWF#_shapecount)
- [\_textFieldsCount](../wiki/SupercellSWF#_textfieldscount)
- [banks](../wiki/SupercellSWF#banks)
- [buffer](../wiki/SupercellSWF#buffer)
- [compression](../wiki/SupercellSWF#compression)
- [exports](../wiki/SupercellSWF#exports)
- [hasExternalTexture](../wiki/SupercellSWF#hasexternaltexture)
- [highresPostfix](../wiki/SupercellSWF#highrespostfix)
- [lowresPostfix](../wiki/SupercellSWF#lowrespostfix)
- [progress](../wiki/SupercellSWF#progress)
- [resources](../wiki/SupercellSWF#resources)
- [textures](../wiki/SupercellSWF#textures)
- [useLowresTexture](../wiki/SupercellSWF#uselowrestexture)
- [useUncommonTexture](../wiki/SupercellSWF#useuncommontexture)

### Methods

- [clone](../wiki/SupercellSWF#clone)
- [fromJSON](../wiki/SupercellSWF#fromjson)
- [load](../wiki/SupercellSWF#load)
- [loadAsset](../wiki/SupercellSWF#loadasset)
- [loadExternalTexture](../wiki/SupercellSWF#loadexternaltexture)
- [parseTags](../wiki/SupercellSWF#parsetags)
- [save](../wiki/SupercellSWF#save)
- [saveAsset](../wiki/SupercellSWF#saveasset)
- [saveExternalTexture](../wiki/SupercellSWF#saveexternaltexture)
- [toJSON](../wiki/SupercellSWF#tojson)

## Constructors

### constructor

• **new SupercellSWF**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`Omit`<[`SupercellSWF`](../wiki/SupercellSWF), ``"progress"`` \| ``"load"`` \| ``"save"`` \| ``"clone"`` \| ``"toJSON"`` \| ``"fromJSON"`` \| ``"loadAsset"`` \| ``"loadExternalTexture"`` \| ``"saveAsset"`` \| ``"saveExternalTexture"``\>\> |

#### Defined in

[lib/swf.ts:133](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L133)

## Properties

### \_modifiersCount

• `Private` **\_modifiersCount**: `number` = `0`

#### Defined in

[lib/swf.ts:131](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L131)

___

### \_movieClipsCount

• `Private` **\_movieClipsCount**: `number` = `0`

#### Defined in

[lib/swf.ts:129](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L129)

___

### \_shapeCount

• `Private` **\_shapeCount**: `number` = `0`

#### Defined in

[lib/swf.ts:128](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L128)

___

### \_textFieldsCount

• `Private` **\_textFieldsCount**: `number` = `0`

#### Defined in

[lib/swf.ts:130](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L130)

___

### banks

• **banks**: [`TransformBank`](../wiki/TransformBank)[] = `[]`

List with transformation banks whose index is used in movie clips.

#### Defined in

[lib/swf.ts:116](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L116)

___

### buffer

• **buffer**: [`ScBuffer`](../wiki/ScBuffer)

A variable that is needed to read and write sc by different classes and methods.

#### Defined in

[lib/swf.ts:126](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L126)

___

### compression

• **compression**: [`COMPRESSION`](../wiki/COMPRESSION) = `COMPRESSION.NONE`

Specifies which compression method the file will use. Please note that there is no compression by default, and the file may crash.

#### Defined in

[lib/swf.ts:75](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L75)

___

### exports

• **exports**: [`Exports`](../wiki/Exports)

Storage of export names for movie clips.

#### Defined in

[lib/swf.ts:96](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L96)

___

### hasExternalTexture

• **hasExternalTexture**: `boolean` = `false`

When enabled, uses second file for textures, otherwise writes everything to one file.

#### Defined in

[lib/swf.ts:80](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L80)

___

### highresPostfix

• **highresPostfix**: `string` = `'_highres'`

Postfix for uncammon texture.

#### Defined in

[lib/swf.ts:106](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L106)

___

### lowresPostfix

• **lowresPostfix**: `string` = `'_lowres'`

Postfix for uncammon lowres texture.

#### Defined in

[lib/swf.ts:111](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L111)

___

### progress

• **progress**: [`State`](../wiki/Exports#state)

A function to notify about module actions.
Useful for custom message processing.

**`Param`**

State or type of message that module sends

**`Param`**

Message properties. Usually stores a percentage of progress.

#### Defined in

[lib/swf.ts:144](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L144)

___

### resources

• **resources**: `Object` = `{}`

Dictionary with all resources that have id.

#### Defined in

[lib/swf.ts:121](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L121)

___

### textures

• **textures**: [`Texture`](../wiki/Texture)[] = `[]`

Array of textures (or "spritesheets").

#### Defined in

[lib/swf.ts:101](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L101)

___

### useLowresTexture

• **useLowresTexture**: `boolean` = `false`

Ыpecifies whether file can automatically use lowres file.

#### Defined in

[lib/swf.ts:91](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L91)

___

### useUncommonTexture

• **useUncommonTexture**: `boolean` = `false`

When this and hasExternalTexture variable is enabled,
creates a texture file with highresPostfix and a lowres file with lowresPostfix, regardless of whether hasLowresTexture is enabled.

#### Defined in

[lib/swf.ts:86](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L86)

## Methods

### clone

▸ **clone**(): [`SupercellSWF`](../wiki/SupercellSWF)

Clones a SupercellSWF object.

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

SupercellSWF clone

#### Defined in

[lib/swf.ts:595](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L595)

___

### fromJSON

▸ **fromJSON**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`JSONObject`](../wiki/JSONObject) |

#### Returns

`void`

#### Defined in

[lib/swf.ts:499](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L499)

___

### load

▸ **load**(`path`): [`SupercellSWF`](../wiki/SupercellSWF)

Loads content of .sc file with texture.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

#### Defined in

[lib/swf.ts:200](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L200)

___

### loadAsset

▸ **loadAsset**(`path`): [`SupercellSWF`](../wiki/SupercellSWF)

Loads content of .sc file only, for example, if you need to edit something only in .sc file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

Current SupercellSWF instance

#### Defined in

[lib/swf.ts:235](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L235)

___

### loadExternalTexture

▸ **loadExternalTexture**(`path`): [`SupercellSWF`](../wiki/SupercellSWF)

Loads content of _tex.sс file only, for example, for some kind of texture processing.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to _tex.sc file |

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

Current SupercellSWF instance

#### Defined in

[lib/swf.ts:267](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L267)

___

### parseTags

▸ `Private` **parseTags**(): `void`

#### Returns

`void`

#### Defined in

[lib/swf.ts:619](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L619)

___

### save

▸ **save**(`path`): `void`

Saves all instance data to a .sc file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

`void`

#### Defined in

[lib/swf.ts:285](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L285)

___

### saveAsset

▸ **saveAsset**(`path`): `void`

Saves instance content only, no external texture if enabled.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

`void`

#### Defined in

[lib/swf.ts:306](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L306)

___

### saveExternalTexture

▸ **saveExternalTexture**(`path`, `isLowres`): `void`

Saves all textures to an external _tex.sc file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to _tex.sc file |
| `isLowres` | `boolean` | Writes low resolution textures |

#### Returns

`void`

#### Defined in

[lib/swf.ts:436](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L436)

___

### toJSON

▸ **toJSON**(`includeBanks?`): `Object`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `includeBanks` | `boolean` | `true` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `compression` | `string` |
| `hasExternalTexture` | `boolean` |
| `highresPostfix` | `string` |
| `lowresPostfix` | `string` |
| `modifiers` | {} |
| `movieClips` | {} |
| `shapes` | {} |
| `textFields` | {} |
| `textures` | [`Texture`](../wiki/Texture)[] |
| `useLowresTexture` | `boolean` |
| `useUncommonTexture` | `boolean` |

#### Defined in

[lib/swf.ts:451](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/swf.ts#L451)
