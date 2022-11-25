# Class: SupercellSWF

The main class that allows you to read and write .sc files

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
- [hasLowresTexture](../wiki/SupercellSWF#haslowrestexture)
- [highresPostfix](../wiki/SupercellSWF#highrespostfix)
- [lowresPostfix](../wiki/SupercellSWF#lowrespostfix)
- [progress](../wiki/SupercellSWF#progress)
- [resources](../wiki/SupercellSWF#resources)
- [textures](../wiki/SupercellSWF#textures)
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
| `options?` | `Partial`<`Omit`<[`SupercellSWF`](../wiki/SupercellSWF), ``"progress"`` \| ``"load"`` \| ``"toJSON"`` \| ``"save"`` \| ``"fromJSON"`` \| ``"clone"`` \| ``"loadAsset"`` \| ``"loadExternalTexture"`` \| ``"saveAsset"`` \| ``"saveExternalTexture"``\>\> |

#### Defined in

[src/lib/swf.ts:107](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L107)

## Properties

### \_modifiersCount

• `Private` **\_modifiersCount**: `number` = `0`

#### Defined in

[src/lib/swf.ts:105](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L105)

___

### \_movieClipsCount

• `Private` **\_movieClipsCount**: `number` = `0`

#### Defined in

[src/lib/swf.ts:103](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L103)

___

### \_shapeCount

• `Private` **\_shapeCount**: `number` = `0`

#### Defined in

[src/lib/swf.ts:102](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L102)

___

### \_textFieldsCount

• `Private` **\_textFieldsCount**: `number` = `0`

#### Defined in

[src/lib/swf.ts:104](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L104)

___

### banks

• **banks**: [`TransformBank`](../wiki/TransformBank)[] = `[]`

List with transformation banks whose index is used in movie clips

#### Defined in

[src/lib/swf.ts:90](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L90)

___

### buffer

• **buffer**: [`ScBuffer`](../wiki/ScBuffer)

A variable that is needed to read and write sc by different classes and methods

#### Defined in

[src/lib/swf.ts:100](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L100)

___

### compression

• **compression**: [`COMPRESSION`](../wiki/COMPRESSION) = `COMPRESSION.NONE`

Specifies which compression method the file will use. Please note that there is no compression by default, and the file may crash.

#### Defined in

[src/lib/swf.ts:50](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L50)

___

### exports

• **exports**: [`Exports`](../wiki/Exports)

Storage of export names for movie clips

#### Defined in

[src/lib/swf.ts:70](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L70)

___

### hasExternalTexture

• **hasExternalTexture**: `boolean` = `false`

When enabled, uses second file for textures, otherwise writes everything to one file.

#### Defined in

[src/lib/swf.ts:55](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L55)

___

### hasLowresTexture

• **hasLowresTexture**: `boolean` = `false`

When this and hasExternalTexture variable is enabled creates a new file that contains low quality textures.

#### Defined in

[src/lib/swf.ts:60](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L60)

___

### highresPostfix

• **highresPostfix**: `string` = `'_highres'`

Postfix for uncammon texture

#### Defined in

[src/lib/swf.ts:80](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L80)

___

### lowresPostfix

• **lowresPostfix**: `string` = `'_lowres'`

Postfix for uncammon lowres texture

#### Defined in

[src/lib/swf.ts:85](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L85)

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

[src/lib/swf.ts:117](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L117)

___

### resources

• **resources**: `Object` = `{}`

Dictionary with all resources that have id

#### Defined in

[src/lib/swf.ts:95](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L95)

___

### textures

• **textures**: [`Texture`](../wiki/Texture)[] = `[]`

Array of textures (or spritesheets)

#### Defined in

[src/lib/swf.ts:75](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L75)

___

### useUncommonTexture

• **useUncommonTexture**: `boolean` = `false`

When this and hasExternalTexture variable is enabled,
 creates a texture file with highresPostfix and a lowres file with lowresPostfix, regardless of whether hasLowresTexture is enabled.

#### Defined in

[src/lib/swf.ts:65](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L65)

## Methods

### clone

▸ **clone**(): [`SupercellSWF`](../wiki/SupercellSWF)

Clones a SupercellSWF object

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

SupercellSWF clone

#### Defined in

[src/lib/swf.ts:519](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L519)

___

### fromJSON

▸ **fromJSON**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

`void`

#### Defined in

[src/lib/swf.ts:456](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L456)

___

### load

▸ **load**(`path`): [`SupercellSWF`](../wiki/SupercellSWF)

Loads content of .sc file with texture

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

#### Defined in

[src/lib/swf.ts:158](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L158)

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

[src/lib/swf.ts:194](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L194)

___

### loadExternalTexture

▸ **loadExternalTexture**(`path`): [`SupercellSWF`](../wiki/SupercellSWF)

Loads content of _tex.sс file only, for example, for some kind of texture processing

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to _tex.sc file |

#### Returns

[`SupercellSWF`](../wiki/SupercellSWF)

Current SupercellSWF instance

#### Defined in

[src/lib/swf.ts:226](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L226)

___

### parseTags

▸ `Private` **parseTags**(): `void`

#### Returns

`void`

#### Defined in

[src/lib/swf.ts:543](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L543)

___

### save

▸ **save**(`path`): `void`

Saves all instance data to a .sc file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

`void`

#### Defined in

[src/lib/swf.ts:243](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L243)

___

### saveAsset

▸ **saveAsset**(`path`): `void`

Saves instance content only, no external texture if enabled

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to .sc file |

#### Returns

`void`

#### Defined in

[src/lib/swf.ts:266](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L266)

___

### saveExternalTexture

▸ **saveExternalTexture**(`path`, `isLowres`): `void`

Saves all textures to an external _tex.sc file

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to _tex.sc file |
| `isLowres` | `boolean` | Writes low resolution textures |

#### Returns

`void`

#### Defined in

[src/lib/swf.ts:394](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L394)

___

### toJSON

▸ **toJSON**(`transformsToInstance?`): `Object`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `transformsToInstance` | `boolean` | `false` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `compression` | `string` |
| `hasExternalTexture` | `boolean` |
| `hasLowresTexture` | `boolean` |
| `highresPostfix` | `string` |
| `lowresPostfix` | `string` |
| `modifiers` | {} |
| `movieClips` | {} |
| `shapes` | {} |
| `textFields` | {} |
| `textures` | [`Texture`](../wiki/Texture)[] |
| `useUncommonTexture` | `boolean` |

#### Defined in

[src/lib/swf.ts:408](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L408)
