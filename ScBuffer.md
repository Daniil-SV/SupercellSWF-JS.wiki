# Class: ScBuffer

Class for reading supercell binary files

## Table of contents

### Constructors

- [constructor](../wiki/ScBuffer#constructor)

### Properties

- [\_buff](../wiki/ScBuffer#_buff)
- [\_encoding](../wiki/ScBuffer#_encoding)
- [\_readOffset](../wiki/ScBuffer#_readoffset)
- [\_writeOffset](../wiki/ScBuffer#_writeoffset)
- [isLittleEndian](../wiki/ScBuffer#islittleendian)
- [length](../wiki/ScBuffer#length)

### Accessors

- [encoding](../wiki/ScBuffer#encoding)
- [internalBuffer](../wiki/ScBuffer#internalbuffer)
- [readOffset](../wiki/ScBuffer#readoffset)
- [writeOffset](../wiki/ScBuffer#writeoffset)

### Methods

- [\_ensureCapacity](../wiki/ScBuffer#_ensurecapacity)
- [\_ensureWriteable](../wiki/ScBuffer#_ensurewriteable)
- [\_handleBuffer](../wiki/ScBuffer#_handlebuffer)
- [\_handleString](../wiki/ScBuffer#_handlestring)
- [\_insertNumberValue](../wiki/ScBuffer#_insertnumbervalue)
- [\_readNumberValue](../wiki/ScBuffer#_readnumbervalue)
- [\_writeNumberValue](../wiki/ScBuffer#_writenumbervalue)
- [clear](../wiki/ScBuffer#clear)
- [ensureInsertable](../wiki/ScBuffer#ensureinsertable)
- [ensureReadable](../wiki/ScBuffer#ensurereadable)
- [fill](../wiki/ScBuffer#fill)
- [insertBuffer](../wiki/ScBuffer#insertbuffer)
- [insertBufferNT](../wiki/ScBuffer#insertbuffernt)
- [insertFloat](../wiki/ScBuffer#insertfloat)
- [insertFloatBE](../wiki/ScBuffer#insertfloatbe)
- [insertFloatLE](../wiki/ScBuffer#insertfloatle)
- [insertInt16](../wiki/ScBuffer#insertint16)
- [insertInt16BE](../wiki/ScBuffer#insertint16be)
- [insertInt16LE](../wiki/ScBuffer#insertint16le)
- [insertInt32](../wiki/ScBuffer#insertint32)
- [insertInt32BE](../wiki/ScBuffer#insertint32be)
- [insertInt32LE](../wiki/ScBuffer#insertint32le)
- [insertInt8](../wiki/ScBuffer#insertint8)
- [insertString](../wiki/ScBuffer#insertstring)
- [insertStringNT](../wiki/ScBuffer#insertstringnt)
- [insertUInt16](../wiki/ScBuffer#insertuint16)
- [insertUInt16BE](../wiki/ScBuffer#insertuint16be)
- [insertUInt16LE](../wiki/ScBuffer#insertuint16le)
- [insertUInt32](../wiki/ScBuffer#insertuint32)
- [insertUInt32BE](../wiki/ScBuffer#insertuint32be)
- [insertUInt32LE](../wiki/ScBuffer#insertuint32le)
- [insertUInt8](../wiki/ScBuffer#insertuint8)
- [lzmaCompress](../wiki/ScBuffer#lzmacompress)
- [readASCII](../wiki/ScBuffer#readascii)
- [readBoolean](../wiki/ScBuffer#readboolean)
- [readBuffer](../wiki/ScBuffer#readbuffer)
- [readBufferNT](../wiki/ScBuffer#readbuffernt)
- [readFloat](../wiki/ScBuffer#readfloat)
- [readFloatBE](../wiki/ScBuffer#readfloatbe)
- [readFloatLE](../wiki/ScBuffer#readfloatle)
- [readInt16](../wiki/ScBuffer#readint16)
- [readInt16BE](../wiki/ScBuffer#readint16be)
- [readInt16LE](../wiki/ScBuffer#readint16le)
- [readInt32](../wiki/ScBuffer#readint32)
- [readInt32BE](../wiki/ScBuffer#readint32be)
- [readInt32LE](../wiki/ScBuffer#readint32le)
- [readInt8](../wiki/ScBuffer#readint8)
- [readString](../wiki/ScBuffer#readstring)
- [readStringNT](../wiki/ScBuffer#readstringnt)
- [readTwip](../wiki/ScBuffer#readtwip)
- [readUInt16](../wiki/ScBuffer#readuint16)
- [readUInt16BE](../wiki/ScBuffer#readuint16be)
- [readUInt16LE](../wiki/ScBuffer#readuint16le)
- [readUInt32](../wiki/ScBuffer#readuint32)
- [readUInt32BE](../wiki/ScBuffer#readuint32be)
- [readUInt32LE](../wiki/ScBuffer#readuint32le)
- [readUInt8](../wiki/ScBuffer#readuint8)
- [remaining](../wiki/ScBuffer#remaining)
- [saveTag](../wiki/ScBuffer#savetag)
- [skip](../wiki/ScBuffer#skip)
- [toBuffer](../wiki/ScBuffer#tobuffer)
- [toCompressed](../wiki/ScBuffer#tocompressed)
- [toString](../wiki/ScBuffer#tostring)
- [writeASCII](../wiki/ScBuffer#writeascii)
- [writeBoolean](../wiki/ScBuffer#writeboolean)
- [writeBuffer](../wiki/ScBuffer#writebuffer)
- [writeBufferNT](../wiki/ScBuffer#writebuffernt)
- [writeFloat](../wiki/ScBuffer#writefloat)
- [writeFloatBE](../wiki/ScBuffer#writefloatbe)
- [writeFloatLE](../wiki/ScBuffer#writefloatle)
- [writeInt16](../wiki/ScBuffer#writeint16)
- [writeInt16BE](../wiki/ScBuffer#writeint16be)
- [writeInt16LE](../wiki/ScBuffer#writeint16le)
- [writeInt32](../wiki/ScBuffer#writeint32)
- [writeInt32BE](../wiki/ScBuffer#writeint32be)
- [writeInt32LE](../wiki/ScBuffer#writeint32le)
- [writeInt8](../wiki/ScBuffer#writeint8)
- [writeString](../wiki/ScBuffer#writestring)
- [writeStringNT](../wiki/ScBuffer#writestringnt)
- [writeTwip](../wiki/ScBuffer#writetwip)
- [writeUInt16](../wiki/ScBuffer#writeuint16)
- [writeUInt16BE](../wiki/ScBuffer#writeuint16be)
- [writeUInt16LE](../wiki/ScBuffer#writeuint16le)
- [writeUInt32](../wiki/ScBuffer#writeuint32)
- [writeUInt32BE](../wiki/ScBuffer#writeuint32be)
- [writeUInt32LE](../wiki/ScBuffer#writeuint32le)
- [writeUInt8](../wiki/ScBuffer#writeuint8)
- [zstdCompress](../wiki/ScBuffer#zstdcompress)
- [fromBuffer](../wiki/ScBuffer#frombuffer)
- [fromCompressed](../wiki/ScBuffer#fromcompressed)
- [fromSize](../wiki/ScBuffer#fromsize)
- [isOptions](../wiki/ScBuffer#isoptions)
- [lzmaDecompress](../wiki/ScBuffer#lzmadecompress)
- [zstdDecompress](../wiki/ScBuffer#zstddecompress)

## Constructors

### constructor

• **new ScBuffer**(`options?`)

Creates a new ScBuffer instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | `Partial`<[`ScBufferOptions`](../wiki/ScBufferOptions)\> | The ScBufferOptions to apply to this instance. |

#### Defined in

[lib/buffer.ts:161](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L161)

## Properties

### \_buff

• `Private` **\_buff**: `Buffer`

#### Defined in

[lib/buffer.ts:152](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L152)

___

### \_encoding

• `Private` **\_encoding**: `BufferEncoding` = `DEFAULT_ENCODING`

#### Defined in

[lib/buffer.ts:151](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L151)

___

### \_readOffset

• `Private` **\_readOffset**: `number` = `0`

#### Defined in

[lib/buffer.ts:154](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L154)

___

### \_writeOffset

• `Private` **\_writeOffset**: `number` = `0`

#### Defined in

[lib/buffer.ts:153](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L153)

___

### isLittleEndian

• **isLittleEndian**: `boolean` = `true`

#### Defined in

[lib/buffer.ts:149](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L149)

___

### length

• **length**: `number` = `0`

#### Defined in

[lib/buffer.ts:148](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L148)

## Accessors

### encoding

• `get` **encoding**(): `BufferEncoding`

Gets the currently set string encoding of the ScBuffer instance.

#### Returns

`BufferEncoding`

The string Buffer encoding currently set.

#### Defined in

[lib/buffer.ts:125](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L125)

• `set` **encoding**(`encoding`): `void`

Sets the string encoding of the ScBuffer instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encoding` | `BufferEncoding` | The string Buffer encoding to set. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:134](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L134)

___

### internalBuffer

• `get` **internalBuffer**(): `Buffer`

Gets the underlying internal Buffer. (This includes unmanaged data in the Buffer)

#### Returns

`Buffer`

The Buffer value.

#### Defined in

[lib/buffer.ts:145](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L145)

___

### readOffset

• `get` **readOffset**(): `number`

Gets the current read offset value of the ScBuffer instance.

#### Returns

`number`

#### Defined in

[lib/buffer.ts:81](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L81)

• `set` **readOffset**(`offset`): `void`

Sets the read offset value of the ScBuffer instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset` | `number` | The offset value to set. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:90](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L90)

___

### writeOffset

• `get` **writeOffset**(): `number`

Gets the current write offset value of the ScBuffer instance.

#### Returns

`number`

#### Defined in

[lib/buffer.ts:102](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L102)

• `set` **writeOffset**(`offset`): `void`

Sets the write offset value of the ScBuffer instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset` | `number` | The offset value to set. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:111](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L111)

## Methods

### \_ensureCapacity

▸ `Private` **_ensureCapacity**(`minLength`): `void`

Ensures that the internal Buffer is large enough to write at least the given amount of data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `minLength` | `number` | The minimum length of the data needs to be written. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:1565](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1565)

___

### \_ensureWriteable

▸ `Private` **_ensureWriteable**(`dataLength`, `offset?`): `void`

Ensures that the internal Buffer is large enough to write data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dataLength` | `number` | The length of the data that needs to be written. |
| `offset?` | `number` | The offset of the data to be written (defaults to writeOffset). |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:1548](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1548)

___

### \_handleBuffer

▸ `Private` **_handleBuffer**(`value`, `isInsert`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Handles writing or insert of a Buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | The Buffer to write. |
| `isInsert` | `boolean` | - |
| `offset?` | `number` | The offset to write the Buffer to. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

#### Defined in

[lib/buffer.ts:1463](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1463)

___

### \_handleString

▸ `Private` **_handleString**(`value`, `isInsert`, `offset?`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Handles inserting and writing strings.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | The String value to insert. |
| `isInsert` | `boolean` | True if inserting a string, false if writing. |
| `offset?` | `number` | - |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

#### Defined in

[lib/buffer.ts:1404](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1404)

___

### \_insertNumberValue

▸ `Private` **_insertNumberValue**<`T`\>(`func`, `byteSize`, `value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a numeric number value based on the given offset and value.

**`Typeparam`**

The type of the value to be written

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `number` \| `bigint` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (`value`: `T`, `offset`: `number`) => `number` | The function to write data on the internal Buffer with. |
| `byteSize` | `number` | The number of bytes written. |
| `value` | `T` | The number value to write. |
| `offset` | `number` | the offset to write the number at (REQUIRED). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1617](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1617)

___

### \_readNumberValue

▸ `Private` **_readNumberValue**<`T`\>(`func`, `byteSize`, `offset?`): `T`

Reads a numeric number value using the provided function.

**`Typeparam`**

The type of the value to be read

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (`offset`: `number`) => `T` | The function to read data on the internal Buffer with. |
| `byteSize` | `number` | The number of bytes read. |
| `offset?` | `number` | The offset to read from. When this is not provided, the managed readOffset is used instead. |

#### Returns

`T`

the number value

#### Defined in

[lib/buffer.ts:1591](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1591)

___

### \_writeNumberValue

▸ `Private` **_writeNumberValue**<`T`\>(`func`, `byteSize`, `value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a numeric number value based on the given offset and value.

**`Typeparam`**

The type of the value to be written

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `number` \| `bigint` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (`value`: `T`, `offset`: `number`) => `number` | The function to write data on the internal Buffer with. |
| `byteSize` | `number` | The number of bytes written. |
| `value` | `T` | The number value to write. |
| `offset?` | `number` | the offset to write the number at (REQUIRED). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1649](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1649)

___

### clear

▸ **clear**(): [`ScBuffer`](../wiki/ScBuffer)

Clears the ScBuffer instance to its original empty state.

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

#### Defined in

[lib/buffer.ts:1361](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1361)

___

### ensureInsertable

▸ `Private` **ensureInsertable**(`dataLength`, `offset`): `void`

Ensures that the internal Buffer is large enough to insert data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dataLength` | `number` | The length of the data that needs to be written. |
| `offset` | `number` | The offset of the data to be written. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:1523](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1523)

___

### ensureReadable

▸ `Private` **ensureReadable**(`length`, `offset?`): `void`

Ensures that the internal Buffer is large enough to read data.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length` | `number` | The length of the data that needs to be read. |
| `offset?` | `number` | The offset of the data that needs to be read. |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:1498](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1498)

___

### fill

▸ **fill**(`length`): `void`

Pads given number of bytes with zeros.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length` | `number` | Number of padding bytes |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:485](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L485)

___

### insertBuffer

▸ **insertBuffer**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Writes a Buffer to the current write position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | The Buffer to write. |
| `offset` | `number` | The offset to write the Buffer to. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1278](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1278)

___

### insertBufferNT

▸ **insertBufferNT**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a null-terminated Buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | The Buffer to write. |
| `offset` | `number` | The offset to write the Buffer to. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1327](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1327)

___

### insertFloat

▸ **insertFloat**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a Float value with specified endianness at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1121](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1121)

___

### insertFloatBE

▸ **insertFloatBE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a FloatBE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1073](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1073)

___

### insertFloatLE

▸ **insertFloatLE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a FloatLE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1097](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1097)

___

### insertInt16

▸ **insertInt16**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int16 value with specified endianness at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:703](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L703)

___

### insertInt16BE

▸ **insertInt16BE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int16BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:667](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L667)

___

### insertInt16LE

▸ **insertInt16LE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int16LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:691](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L691)

___

### insertInt32

▸ **insertInt32**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int32 value with specified endianness at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert |
| `offset` | `number` | The offset to insert the value at |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:775](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L775)

___

### insertInt32BE

▸ **insertInt32BE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int32BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:739](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L739)

___

### insertInt32LE

▸ **insertInt32LE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int32LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:763](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L763)

___

### insertInt8

▸ **insertInt8**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an Int8 value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert |
| `offset` | `number` | The offset to insert the value at |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:643](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L643)

___

### insertString

▸ **insertString**(`value`, `offset`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a String

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | The String value to insert. |
| `offset` | `number` | The offset to insert the string at. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1164](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1164)

___

### insertStringNT

▸ **insertStringNT**(`value`, `offset`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Inserts a null-terminated String.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | The String value to write. |
| `offset` | `number` | The offset to write the string to, or the BufferEncoding to use. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1222](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1222)

___

### insertUInt16

▸ **insertUInt16**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt16 value with specified endianness at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:936](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L936)

___

### insertUInt16BE

▸ **insertUInt16BE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt16BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:900](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L900)

___

### insertUInt16LE

▸ **insertUInt16LE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt16LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:924](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L924)

___

### insertUInt32

▸ **insertUInt32**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt32 value with specified endianness at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1008](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1008)

___

### insertUInt32BE

▸ **insertUInt32BE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt32BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:972](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L972)

___

### insertUInt32LE

▸ **insertUInt32LE**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt32LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:996](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L996)

___

### insertUInt8

▸ **insertUInt8**(`value`, `offset`): [`ScBuffer`](../wiki/ScBuffer)

Inserts an UInt8 value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to insert. |
| `offset` | `number` | The offset to insert the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:876](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L876)

___

### lzmaCompress

▸ **lzmaCompress**(`mode?`): `Buffer`

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `mode` | ``0`` \| ``1`` | `1` | LZMA compressing mode (0 - LZMA FAST, 1 - LZMA NORMAL) |

#### Returns

`Buffer`

Compressed LZMA buffer

#### Defined in

[lib/buffer.ts:401](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L401)

___

### readASCII

▸ **readASCII**(): `string`

Reads a sc string.

#### Returns

`string`

#### Defined in

[lib/buffer.ts:511](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L511)

___

### readBoolean

▸ **readBoolean**(): `boolean`

Reads boolean.

#### Returns

`boolean`

#### Defined in

[lib/buffer.ts:541](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L541)

___

### readBuffer

▸ **readBuffer**(`length?`): `Buffer`

Reads a Buffer from the internal read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length?` | `number` | The length of data to read as a Buffer. |

#### Returns

`Buffer`

#### Defined in

[lib/buffer.ts:1254](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1254)

___

### readBufferNT

▸ **readBufferNT**(): `Buffer`

Reads a null-terminated Buffer from the current read poisiton.

#### Returns

`Buffer`

#### Defined in

[lib/buffer.ts:1299](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1299)

___

### readFloat

▸ **readFloat**(`offset?`): `number`

Reads an Float value with specified endianness from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:1049](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1049)

___

### readFloatBE

▸ **readFloatBE**(`offset?`): `number`

Reads an FloatBE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:1031](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1031)

___

### readFloatLE

▸ **readFloatLE**(`offset?`): `number`

Reads an FloatLE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:1040](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1040)

___

### readInt16

▸ **readInt16**(`offset?`): `number`

Reads an Int16 value with specified endianness from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:591](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L591)

___

### readInt16BE

▸ **readInt16BE**(`offset?`): `number`

Reads an Int16BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:573](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L573)

___

### readInt16LE

▸ **readInt16LE**(`offset?`): `number`

Reads an Int16LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:582](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L582)

___

### readInt32

▸ **readInt32**(`offset?`): `number`

Reads an Int32 value with specified endianness from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:618](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L618)

___

### readInt32BE

▸ **readInt32BE**(`offset?`): `number`

Reads an Int32BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:600](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L600)

___

### readInt32LE

▸ **readInt32LE**(`offset?`): `number`

Reads an Int32LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:609](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L609)

___

### readInt8

▸ **readInt8**(`offset?`): `number`

Reads an Int8 value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:564](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L564)

___

### readString

▸ **readString**(`length?`, `encoding?`): `string`

Reads a String from the current read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length?` | `number` | The number of bytes to read as a String |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for the string (Defaults to instance level encoding). |

#### Returns

`string`

#### Defined in

[lib/buffer.ts:1133](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1133)

___

### readStringNT

▸ **readStringNT**(`encoding?`): `string`

Reads a null-terminated String from the current read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for the string (Defaults to instance level encoding). |

#### Returns

`string`

#### Defined in

[lib/buffer.ts:1188](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1188)

___

### readTwip

▸ **readTwip**(): `number`

Reads "twip".

#### Returns

`number`

#### Defined in

[lib/buffer.ts:492](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L492)

___

### readUInt16

▸ **readUInt16**(`offset?`): `number`

Reads an UInt16 value with specified endianness from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:825](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L825)

___

### readUInt16BE

▸ **readUInt16BE**(`offset?`): `number`

Reads an UInt16BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:807](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L807)

___

### readUInt16LE

▸ **readUInt16LE**(`offset?`): `number`

Reads an UInt16LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:816](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L816)

___

### readUInt32

▸ **readUInt32**(`offset?`): `number`

Reads an UInt32 value with specified endianness from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:852](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L852)

___

### readUInt32BE

▸ **readUInt32BE**(`offset?`): `number`

Reads an UInt32BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:834](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L834)

___

### readUInt32LE

▸ **readUInt32LE**(`offset?`): `number`

Reads an UInt32LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:843](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L843)

___

### readUInt8

▸ **readUInt8**(`offset?`): `number`

Reads an UInt8 value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | The offset to read data from |

#### Returns

`number`

#### Defined in

[lib/buffer.ts:798](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L798)

___

### remaining

▸ **remaining**(): `number`

Gets the remaining data left to be read from the ScBuffer instance.

#### Returns

`number`

#### Defined in

[lib/buffer.ts:1371](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1371)

___

### saveTag

▸ **saveTag**(`tag`, `buffer?`): [`ScBuffer`](../wiki/ScBuffer)

Writes SC tag.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `tag` | `number` | `undefined` | Tag |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | `undefined` | Tag buffer |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:457](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L457)

___

### skip

▸ **skip**(`length`): `void`

Skips given number of bytes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length` | `number` | Bytes count to skip |

#### Returns

`void`

#### Defined in

[lib/buffer.ts:472](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L472)

___

### toBuffer

▸ **toBuffer**(): `Buffer`

Gets the value of the internal managed Buffer (Includes managed data only)

#### Returns

`Buffer`

#### Defined in

[lib/buffer.ts:1378](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1378)

___

### toCompressed

▸ **toCompressed**(`method`, `isSWF?`): `Buffer`

Compresses files with specified method.

**`Example`**

```ts
// Csv file decompress
// File reading
let csv = fs.readFileSync('file.csv');
// Compressing
let compressedCsv = ScBuffer.fromBuffer(csv).toCompressed(COMRESSION.LZMA);  //OR ScBuffer.fromBuffer(csv).lzmaCompress();
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `method` | [`COMPRESSION`](../wiki/COMPRESSION) | `undefined` | Compression method |
| `isSWF` | `boolean` | `false` | Indicates whether buffer is a .sc file |

#### Returns

`Buffer`

Compressed buffer

*

#### Defined in

[lib/buffer.ts:365](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L365)

___

### toString

▸ **toString**(`encoding?`): `string`

Gets the String value of the internal managed Buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encoding?` | `BufferEncoding` | The BufferEncoding to display the Buffer as (defaults to instance level encoding). |

#### Returns

`string`

#### Defined in

[lib/buffer.ts:1387](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1387)

___

### writeASCII

▸ **writeASCII**(`string`): [`ScBuffer`](../wiki/ScBuffer)

Writes a sc string.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `string` | `string` | String to write |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:528](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L528)

___

### writeBoolean

▸ **writeBoolean**(`bool`): [`ScBuffer`](../wiki/ScBuffer)

Writes boolean.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bool` | `boolean` | Boolean to write |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:552](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L552)

___

### writeBuffer

▸ **writeBuffer**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a Buffer to the current write position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | The Buffer to write. |
| `offset?` | `number` | The offset to write the Buffer to. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1292](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1292)

___

### writeBufferNT

▸ **writeBufferNT**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a null-terminated Buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | The Buffer to write. |
| `offset?` | `number` | The offset to write the Buffer to. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1345](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1345)

___

### writeFloat

▸ **writeFloat**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a Float value with specified endianness to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1109](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1109)

___

### writeFloatBE

▸ **writeFloatBE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a FloatBE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1061](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1061)

___

### writeFloatLE

▸ **writeFloatLE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a FloatLE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1085](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1085)

___

### writeInt16

▸ **writeInt16**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int16 value with specified endianness to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:715](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L715)

___

### writeInt16BE

▸ **writeInt16BE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int16BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write |
| `offset?` | `number` | The offset to write the value at |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:655](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L655)

___

### writeInt16LE

▸ **writeInt16LE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int16LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:679](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L679)

___

### writeInt32

▸ **writeInt32**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int32 value with specified endianness to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write |
| `offset?` | `number` | The offset to write the value at |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:787](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L787)

___

### writeInt32BE

▸ **writeInt32BE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int32BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:727](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L727)

___

### writeInt32LE

▸ **writeInt32LE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int32LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:751](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L751)

___

### writeInt8

▸ **writeInt8**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an Int8 value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write |
| `offset?` | `number` | The offset to write the value at |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:630](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L630)

___

### writeString

▸ **writeString**(`value`, `offset?`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a String

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | The String value to write. |
| `offset?` | `number` | The offset to write the string at, or the BufferEncoding to use. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1179](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1179)

___

### writeStringNT

▸ **writeStringNT**(`value`, `offset?`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Writes a null-terminated String.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | The String value to write. |
| `offset?` | `number` | The offset to write the string to, or the BufferEncoding to use. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1240](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1240)

___

### writeTwip

▸ **writeTwip**(`twip`): [`ScBuffer`](../wiki/ScBuffer)

Writes "twip".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `twip` | `number` | Twip number |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:503](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L503)

___

### writeUInt16

▸ **writeUInt16**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt16 value with specified endianness to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:948](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L948)

___

### writeUInt16BE

▸ **writeUInt16BE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt16BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:888](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L888)

___

### writeUInt16LE

▸ **writeUInt16LE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt16LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:912](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L912)

___

### writeUInt32

▸ **writeUInt32**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt32 value with specified endianness to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:1020](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L1020)

___

### writeUInt32BE

▸ **writeUInt32BE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt32BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:960](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L960)

___

### writeUInt32LE

▸ **writeUInt32LE**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt32LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:984](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L984)

___

### writeUInt8

▸ **writeUInt8**(`value`, `offset?`): [`ScBuffer`](../wiki/ScBuffer)

Writes an UInt8 value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | The value to write. |
| `offset?` | `number` | The offset to write the value at. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Current ScBuffer instance

#### Defined in

[lib/buffer.ts:864](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L864)

___

### zstdCompress

▸ **zstdCompress**(`mode?`): `Buffer`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `mode` | ``0`` \| ``1`` | `1` |

#### Returns

`Buffer`

Compressed ZSTD buffer

#### Defined in

[lib/buffer.ts:437](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L437)

___

### fromBuffer

▸ `Static` **fromBuffer**(`buff`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Creates a new ScBuffer instance with the provided Buffer and optional encoding.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buff` | `Uint8Array` \| [`ScBuffer`](../wiki/ScBuffer) \| `Buffer` | The Buffer to use as the internal Buffer value. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for strings. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

New ScBuffer insstance

#### Defined in

[lib/buffer.ts:328](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L328)

___

### fromCompressed

▸ `Static` **fromCompressed**(`buffer`, `isSWF?`): [`CompressOptions`](../wiki/CompressOptions)

Reads and decompresses Supercell compressed file buffer.

**`Example`**

```ts
// Csv file decompress
// File reading
let csv = fs.readFileSync('comressed_file.csv');
// Decompressing
let decompressedCsv = ScBuffer.fromCompressed(csv).buffer.toBuffer();
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `buffer` | `Buffer` | `undefined` | Comressed buffer |
| `isSWF` | `boolean` | `false` | Indicates whether buffer is a .sc file |

#### Returns

[`CompressOptions`](../wiki/CompressOptions)

Array in format [Decompressed buffer, Compress method]

#### Defined in

[lib/buffer.ts:215](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L215)

___

### fromSize

▸ `Static` **fromSize**(`size`, `encoding?`): [`ScBuffer`](../wiki/ScBuffer)

Creates a new ScBuffer instance with the provided internal Buffer size and optional encoding.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `size` | `number` | The size of the internal Buffer. |
| `encoding?` | `BufferEncoding` | The BufferEncoding to use for strings. |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

#### Defined in

[lib/buffer.ts:313](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L313)

___

### isOptions

▸ `Static` **isOptions**(`options`): options is ScBufferOptions

Type checking function that determines if an object is a ScBufferOptions object.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Partial`<[`ScBufferOptions`](../wiki/ScBufferOptions)\> |

#### Returns

options is ScBufferOptions

#### Defined in

[lib/buffer.ts:342](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L342)

___

### lzmaDecompress

▸ `Static` **lzmaDecompress**(`buffer`): [`ScBuffer`](../wiki/ScBuffer)

Decompresses Supercell LZMA buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | `Buffer` | Comressed LZMA buffer |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Decompressed buffer

#### Defined in

[lib/buffer.ts:273](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L273)

___

### zstdDecompress

▸ `Static` **zstdDecompress**(`buffer`): [`ScBuffer`](../wiki/ScBuffer)

Decompresses ZSTD buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buffer` | `Buffer` | Comressed ZSTD buffer |

#### Returns

[`ScBuffer`](../wiki/ScBuffer)

Decompressed buffer

#### Defined in

[lib/buffer.ts:295](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L295)
