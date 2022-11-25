# Enumeration: STATES

Contains all states that SupercellSWF instance sends during some event.

## Table of contents

### Enumeration Members

- [loading](../wiki/STATES#loading)
- [loadingFinish](../wiki/STATES#loadingfinish)
- [resources\_load](../wiki/STATES#resources_load)
- [resources\_save](../wiki/STATES#resources_save)
- [saving](../wiki/STATES#saving)
- [savingFinish](../wiki/STATES#savingfinish)
- [texture\_load](../wiki/STATES#texture_load)
- [texture\_save](../wiki/STATES#texture_save)
- [unknown\_tag](../wiki/STATES#unknown_tag)

## Enumeration Members

### loading

• **loading** = ``0``

Indicates when loading of a file starts. Contains only path to file being loaded.

#### Defined in

[src/lib/swf.ts:17](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L17)

___

### loadingFinish

• **loadingFinish** = ``1``

Indicates when file is fully loaded. Contains path to loaded file.

#### Defined in

[src/lib/swf.ts:19](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L19)

___

### resources\_load

• **resources\_load** = ``4``

Shows progress of resources loading. Has a download percentage in region from 0 to 100.

#### Defined in

[src/lib/swf.ts:25](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L25)

___

### resources\_save

• **resources\_save** = ``5``

Shows progress of resources saving. Has a save percentage in region from 0 to 100

#### Defined in

[src/lib/swf.ts:27](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L27)

___

### saving

• **saving** = ``2``

Indicates when file starts to save. Contains path to file being saved.

#### Defined in

[src/lib/swf.ts:21](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L21)

___

### savingFinish

• **savingFinish** = ``3``

Indicates when file is fully saved. Contains path to saved file.

#### Defined in

[src/lib/swf.ts:23](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L23)

___

### texture\_load

• **texture\_load** = ``6``

Shows progress of texture loading.
 Has an array that contains loading percentage (from 0 to 100)
 and index of texture currently being loaded (maybe -1 if number of textures is not known).

#### Defined in

[src/lib/swf.ts:31](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L31)

___

### texture\_save

• **texture\_save** = ``7``

Shows progress of texture saving.
 Has an array that contains saving percentage (from 0 to 100)
 and index of texture currently being saved

#### Defined in

[src/lib/swf.ts:35](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L35)

___

### unknown\_tag

• **unknown\_tag** = ``8``

Indicates when an unknown tag was found. Quite a rare occurrence.

#### Defined in

[src/lib/swf.ts:37](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/swf.ts#L37)
