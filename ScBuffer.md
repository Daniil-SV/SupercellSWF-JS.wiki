# Class: ScBuffer

Buffer class with additional methods that are needed to read the .sc file

## Hierarchy

- `SmartBuffer`

  ↳ **`ScBuffer`**

## Table of contents

### Constructors

- [constructor](../wiki/ScBuffer#constructor)

### Properties

- [encoding](../wiki/ScBuffer#encoding)
- [internalBuffer](../wiki/ScBuffer#internalbuffer)
- [length](../wiki/ScBuffer#length)
- [readOffset](../wiki/ScBuffer#readoffset)
- [writeOffset](../wiki/ScBuffer#writeoffset)

### Methods

- [clear](../wiki/ScBuffer#clear)
- [destroy](../wiki/ScBuffer#destroy)
- [fill](../wiki/ScBuffer#fill)
- [insertBigInt64BE](../wiki/ScBuffer#insertbigint64be)
- [insertBigInt64LE](../wiki/ScBuffer#insertbigint64le)
- [insertBigUInt64BE](../wiki/ScBuffer#insertbiguint64be)
- [insertBigUInt64LE](../wiki/ScBuffer#insertbiguint64le)
- [insertBuffer](../wiki/ScBuffer#insertbuffer)
- [insertBufferNT](../wiki/ScBuffer#insertbuffernt)
- [insertDoubleBE](../wiki/ScBuffer#insertdoublebe)
- [insertDoubleLE](../wiki/ScBuffer#insertdoublele)
- [insertFloatBE](../wiki/ScBuffer#insertfloatbe)
- [insertFloatLE](../wiki/ScBuffer#insertfloatle)
- [insertInt16BE](../wiki/ScBuffer#insertint16be)
- [insertInt16LE](../wiki/ScBuffer#insertint16le)
- [insertInt32BE](../wiki/ScBuffer#insertint32be)
- [insertInt32LE](../wiki/ScBuffer#insertint32le)
- [insertInt8](../wiki/ScBuffer#insertint8)
- [insertString](../wiki/ScBuffer#insertstring)
- [insertStringNT](../wiki/ScBuffer#insertstringnt)
- [insertUInt16BE](../wiki/ScBuffer#insertuint16be)
- [insertUInt16LE](../wiki/ScBuffer#insertuint16le)
- [insertUInt32BE](../wiki/ScBuffer#insertuint32be)
- [insertUInt32LE](../wiki/ScBuffer#insertuint32le)
- [insertUInt8](../wiki/ScBuffer#insertuint8)
- [readASCII](../wiki/ScBuffer#readascii)
- [readBigInt64BE](../wiki/ScBuffer#readbigint64be)
- [readBigInt64LE](../wiki/ScBuffer#readbigint64le)
- [readBigUInt64BE](../wiki/ScBuffer#readbiguint64be)
- [readBigUInt64LE](../wiki/ScBuffer#readbiguint64le)
- [readBoolean](../wiki/ScBuffer#readboolean)
- [readBuffer](../wiki/ScBuffer#readbuffer)
- [readBufferNT](../wiki/ScBuffer#readbuffernt)
- [readDoubleBE](../wiki/ScBuffer#readdoublebe)
- [readDoubleLE](../wiki/ScBuffer#readdoublele)
- [readFloatBE](../wiki/ScBuffer#readfloatbe)
- [readFloatLE](../wiki/ScBuffer#readfloatle)
- [readInt16BE](../wiki/ScBuffer#readint16be)
- [readInt16LE](../wiki/ScBuffer#readint16le)
- [readInt32BE](../wiki/ScBuffer#readint32be)
- [readInt32LE](../wiki/ScBuffer#readint32le)
- [readInt8](../wiki/ScBuffer#readint8)
- [readString](../wiki/ScBuffer#readstring)
- [readStringNT](../wiki/ScBuffer#readstringnt)
- [readTwip](../wiki/ScBuffer#readtwip)
- [readUInt16BE](../wiki/ScBuffer#readuint16be)
- [readUInt16LE](../wiki/ScBuffer#readuint16le)
- [readUInt32BE](../wiki/ScBuffer#readuint32be)
- [readUInt32LE](../wiki/ScBuffer#readuint32le)
- [readUInt8](../wiki/ScBuffer#readuint8)
- [remaining](../wiki/ScBuffer#remaining)
- [saveTag](../wiki/ScBuffer#savetag)
- [skip](../wiki/ScBuffer#skip)
- [toBuffer](../wiki/ScBuffer#tobuffer)
- [toString](../wiki/ScBuffer#tostring)
- [writeASCII](../wiki/ScBuffer#writeascii)
- [writeBigInt64BE](../wiki/ScBuffer#writebigint64be)
- [writeBigInt64LE](../wiki/ScBuffer#writebigint64le)
- [writeBigUInt64BE](../wiki/ScBuffer#writebiguint64be)
- [writeBigUInt64LE](../wiki/ScBuffer#writebiguint64le)
- [writeBoolean](../wiki/ScBuffer#writeboolean)
- [writeBuffer](../wiki/ScBuffer#writebuffer)
- [writeBufferNT](../wiki/ScBuffer#writebuffernt)
- [writeDoubleBE](../wiki/ScBuffer#writedoublebe)
- [writeDoubleLE](../wiki/ScBuffer#writedoublele)
- [writeFloatBE](../wiki/ScBuffer#writefloatbe)
- [writeFloatLE](../wiki/ScBuffer#writefloatle)
- [writeInt16BE](../wiki/ScBuffer#writeint16be)
- [writeInt16LE](../wiki/ScBuffer#writeint16le)
- [writeInt32BE](../wiki/ScBuffer#writeint32be)
- [writeInt32LE](../wiki/ScBuffer#writeint32le)
- [writeInt8](../wiki/ScBuffer#writeint8)
- [writeString](../wiki/ScBuffer#writestring)
- [writeStringNT](../wiki/ScBuffer#writestringnt)
- [writeTwip](../wiki/ScBuffer#writetwip)
- [writeUInt16BE](../wiki/ScBuffer#writeuint16be)
- [writeUInt16LE](../wiki/ScBuffer#writeuint16le)
- [writeUInt32BE](../wiki/ScBuffer#writeuint32be)
- [writeUInt32LE](../wiki/ScBuffer#writeuint32le)
- [writeUInt8](../wiki/ScBuffer#writeuint8)
- [fromBuffer](../wiki/ScBuffer#frombuffer)
- [fromOptions](../wiki/ScBuffer#fromoptions)
- [fromSc](../wiki/ScBuffer#fromsc)
- [fromSize](../wiki/ScBuffer#fromsize)
- [isSmartBufferOptions](../wiki/ScBuffer#issmartbufferoptions)
- [toSc](../wiki/ScBuffer#tosc)

## Constructors

### constructor

• **new ScBuffer**(`options?`)

Creates a new SmartBuffer instance.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | `SmartBufferOptions` | { SmartBufferOptions } The SmartBufferOptions to apply to this instance. |

#### Inherited from

SmartBuffer.constructor

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:21

## Properties

### encoding

• **encoding**: `BufferEncoding`

Sets the string encoding of the SmartBuffer instance.

**`Param`**

{ BufferEncoding } The string Buffer encoding to set.

#### Inherited from

SmartBuffer.encoding

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:650

___

### internalBuffer

• `Readonly` **internalBuffer**: `Buffer`

Gets the underlying internal Buffer. (This includes unmanaged data in the Buffer)

#### Inherited from

SmartBuffer.internalBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:656

___

### length

• **length**: `number`

#### Inherited from

SmartBuffer.length

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:11

___

### readOffset

• **readOffset**: `number`

Sets the read offset value of the SmartBuffer instance.

**`Param`**

{ Number } - The offset value to set.

#### Inherited from

SmartBuffer.readOffset

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:628

___

### writeOffset

• **writeOffset**: `number`

Sets the write offset value of the SmartBuffer instance.

**`Param`**

{ Number } - The offset value to set.

#### Inherited from

SmartBuffer.writeOffset

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:639

## Methods

### clear

▸ **clear**(): `SmartBuffer`

Clears the SmartBuffer instance to its original empty state.

#### Returns

`SmartBuffer`

#### Inherited from

SmartBuffer.clear

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:611

___

### destroy

▸ **destroy**(): `SmartBuffer`

Destroys the SmartBuffer instance.

#### Returns

`SmartBuffer`

#### Inherited from

SmartBuffer.destroy

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:672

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

[src/lib/buffer.ts:139](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L139)

___

### insertBigInt64BE

▸ **insertBigInt64BE**(`value`, `offset`): `SmartBuffer`

Inserts a BigInt64BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { BigInt } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBigInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:206

___

### insertBigInt64LE

▸ **insertBigInt64LE**(`value`, `offset`): `SmartBuffer`

Inserts a Int64LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { BigInt } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBigInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:224

___

### insertBigUInt64BE

▸ **insertBigUInt64BE**(`value`, `offset`): `SmartBuffer`

Inserts a BigUInt64BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBigUInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:381

___

### insertBigUInt64LE

▸ **insertBigUInt64LE**(`value`, `offset`): `SmartBuffer`

Inserts a BigUInt64LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBigUInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:399

___

### insertBuffer

▸ **insertBuffer**(`value`, `offset`): `SmartBuffer`

Writes a Buffer to the current write position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | { Buffer } The Buffer to write. |
| `offset` | `number` | { Number } The offset to write the Buffer to. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:574

___

### insertBufferNT

▸ **insertBufferNT**(`value`, `offset`): `SmartBuffer`

Inserts a null-terminated Buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | { Buffer } The Buffer to write. |
| `offset` | `number` | { Number } The offset to write the Buffer to. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertBufferNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:598

___

### insertDoubleBE

▸ **insertDoubleBE**(`value`, `offset`): `SmartBuffer`

Inserts a DoubleBE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertDoubleBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:481

___

### insertDoubleLE

▸ **insertDoubleLE**(`value`, `offset`): `SmartBuffer`

Inserts a DoubleLE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertDoubleLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:499

___

### insertFloatBE

▸ **insertFloatBE**(`value`, `offset`): `SmartBuffer`

Inserts a FloatBE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertFloatBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:431

___

### insertFloatLE

▸ **insertFloatLE**(`value`, `offset`): `SmartBuffer`

Inserts a FloatLE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertFloatLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:449

___

### insertInt16BE

▸ **insertInt16BE**(`value`, `offset`): `SmartBuffer`

Inserts an Int16BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:134

___

### insertInt16LE

▸ **insertInt16LE**(`value`, `offset`): `SmartBuffer`

Inserts an Int16LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:152

___

### insertInt32BE

▸ **insertInt32BE**(`value`, `offset`): `SmartBuffer`

Inserts an Int32BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:170

___

### insertInt32LE

▸ **insertInt32LE**(`value`, `offset`): `SmartBuffer`

Inserts an Int32LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:188

___

### insertInt8

▸ **insertInt8**(`value`, `offset`): `SmartBuffer`

Inserts an Int8 value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:116

___

### insertString

▸ **insertString**(`value`, `offset`, `encoding?`): `SmartBuffer`

Inserts a String

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | { String } The String value to insert. |
| `offset` | `number` | { Number } The offset to insert the string at. |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertString

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:519

___

### insertStringNT

▸ **insertStringNT**(`value`, `offset`, `encoding?`): `SmartBuffer`

Inserts a null-terminated String.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | { String } The String value to write. |
| `offset` | `number` | - |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertStringNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:547

___

### insertUInt16BE

▸ **insertUInt16BE**(`value`, `offset`): `SmartBuffer`

Inserts an UInt16BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertUInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:309

___

### insertUInt16LE

▸ **insertUInt16LE**(`value`, `offset`): `SmartBuffer`

Inserts an UInt16LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertUInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:327

___

### insertUInt32BE

▸ **insertUInt32BE**(`value`, `offset`): `SmartBuffer`

Inserts an UInt32BE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertUInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:345

___

### insertUInt32LE

▸ **insertUInt32LE**(`value`, `offset`): `SmartBuffer`

Inserts an UInt32LE value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertUInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:363

___

### insertUInt8

▸ **insertUInt8**(`value`, `offset`): `SmartBuffer`

Inserts an UInt8 value at the given offset value.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to insert. |
| `offset` | `number` | { Number } The offset to insert the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.insertUInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:291

___

### readASCII

▸ **readASCII**(): `string`

Reads a sc string

#### Returns

`string`

String

#### Defined in

[src/lib/buffer.ts:163](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L163)

___

### readBigInt64BE

▸ **readBigInt64BE**(`offset?`): `bigint`

Reads a BigInt64BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`bigint`

#### Inherited from

SmartBuffer.readBigInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:91

___

### readBigInt64LE

▸ **readBigInt64LE**(`offset?`): `bigint`

Reads a BigInt64LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`bigint`

#### Inherited from

SmartBuffer.readBigInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:98

___

### readBigUInt64BE

▸ **readBigUInt64BE**(`offset?`): `bigint`

Reads a BigUInt64BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`bigint`

#### Inherited from

SmartBuffer.readBigUInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:266

___

### readBigUInt64LE

▸ **readBigUInt64LE**(`offset?`): `bigint`

Reads a BigUInt64LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`bigint`

#### Inherited from

SmartBuffer.readBigUInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:273

___

### readBoolean

▸ **readBoolean**(): `boolean`

Reads boolean

#### Returns

`boolean`

Boolean

#### Defined in

[src/lib/buffer.ts:190](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L190)

___

### readBuffer

▸ **readBuffer**(`length?`): `Buffer`

Reads a Buffer from the internal read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `length?` | `number` | { Number } The length of data to read as a Buffer. |

#### Returns

`Buffer`

#### Inherited from

SmartBuffer.readBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:565

___

### readBufferNT

▸ **readBufferNT**(): `Buffer`

Reads a null-terminated Buffer from the current read poisiton.

#### Returns

`Buffer`

#### Inherited from

SmartBuffer.readBufferNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:589

___

### readDoubleBE

▸ **readDoubleBE**(`offset?`): `number`

Reads an DoublEBE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readDoubleBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:456

___

### readDoubleLE

▸ **readDoubleLE**(`offset?`): `number`

Reads an DoubleLE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readDoubleLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:463

___

### readFloatBE

▸ **readFloatBE**(`offset?`): `number`

Reads an FloatBE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readFloatBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:406

___

### readFloatLE

▸ **readFloatLE**(`offset?`): `number`

Reads an FloatLE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readFloatLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:413

___

### readInt16BE

▸ **readInt16BE**(`offset?`): `number`

Reads an Int16BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:63

___

### readInt16LE

▸ **readInt16LE**(`offset?`): `number`

Reads an Int16LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:70

___

### readInt32BE

▸ **readInt32BE**(`offset?`): `number`

Reads an Int32BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:77

___

### readInt32LE

▸ **readInt32LE**(`offset?`): `number`

Reads an Int32LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:84

___

### readInt8

▸ **readInt8**(`offset?`): `number`

Reads an Int8 value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:56

___

### readString

▸ **readString**(`arg1?`, `encoding?`): `string`

Reads a String from the current read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arg1?` | `number` \| `BufferEncoding` | { Number \| String } The number of bytes to read as a String, or the BufferEncoding to use for             the string (Defaults to instance level encoding). |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for the string (Defaults to instance level encoding). |

#### Returns

`string`

#### Inherited from

SmartBuffer.readString

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:509

___

### readStringNT

▸ **readStringNT**(`encoding?`): `string`

Reads a null-terminated String from the current read position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for the string (Defaults to instance level encoding). |

#### Returns

`string`

#### Inherited from

SmartBuffer.readStringNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:537

___

### readTwip

▸ **readTwip**(): `number`

Reads "twip".

#### Returns

`number`

Result twip

#### Defined in

[src/lib/buffer.ts:147](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L147)

___

### readUInt16BE

▸ **readUInt16BE**(`offset?`): `number`

Reads an UInt16BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readUInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:238

___

### readUInt16LE

▸ **readUInt16LE**(`offset?`): `number`

Reads an UInt16LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readUInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:245

___

### readUInt32BE

▸ **readUInt32BE**(`offset?`): `number`

Reads an UInt32BE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readUInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:252

___

### readUInt32LE

▸ **readUInt32LE**(`offset?`): `number`

Reads an UInt32LE value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readUInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:259

___

### readUInt8

▸ **readUInt8**(`offset?`): `number`

Reads an UInt8 value from the current read position or an optionally provided offset.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `offset?` | `number` | { Number } The offset to read data from (optional) |

#### Returns

`number`

#### Inherited from

SmartBuffer.readUInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:231

___

### remaining

▸ **remaining**(): `number`

Gets the remaining data left to be read from the SmartBuffer instance.

#### Returns

`number`

#### Inherited from

SmartBuffer.remaining

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:617

___

### saveTag

▸ **saveTag**(`tag`, `buffer?`): `void`

Writes tag

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `tag` | `number` | `undefined` | Tag |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | `undefined` | Tag buffer |

#### Returns

`void`

#### Defined in

[src/lib/buffer.ts:207](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L207)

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

[src/lib/buffer.ts:127](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L127)

___

### toBuffer

▸ **toBuffer**(): `Buffer`

Gets the value of the internal managed Buffer (Includes managed data only)

#### Returns

`Buffer`

#### Inherited from

SmartBuffer.toBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:662

___

### toString

▸ **toString**(`encoding?`): `string`

Gets the String value of the internal managed Buffer

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to display the Buffer as (defaults to instance level encoding). |

#### Returns

`string`

#### Inherited from

SmartBuffer.toString

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:668

___

### writeASCII

▸ **writeASCII**(`string`): `void`

Writes a sc string

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `string` | `string` | String to write |

#### Returns

`void`

#### Defined in

[src/lib/buffer.ts:177](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L177)

___

### writeBigInt64BE

▸ **writeBigInt64BE**(`value`, `offset?`): `SmartBuffer`

Writes a BigInt64BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { BigInt } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBigInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:197

___

### writeBigInt64LE

▸ **writeBigInt64LE**(`value`, `offset?`): `SmartBuffer`

Writes a BigInt64LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { BigInt } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBigInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:215

___

### writeBigUInt64BE

▸ **writeBigUInt64BE**(`value`, `offset?`): `SmartBuffer`

Writes a BigUInt64BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBigUInt64BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:372

___

### writeBigUInt64LE

▸ **writeBigUInt64LE**(`value`, `offset?`): `SmartBuffer`

Writes a BigUInt64LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `bigint` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBigUInt64LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:390

___

### writeBoolean

▸ **writeBoolean**(`bool`): `void`

Writes boolean

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `bool` | `boolean` | Boolean to write |

#### Returns

`void`

#### Defined in

[src/lib/buffer.ts:198](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L198)

___

### writeBuffer

▸ **writeBuffer**(`value`, `offset?`): `SmartBuffer`

Writes a Buffer to the current write position.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | { Buffer } The Buffer to write. |
| `offset?` | `number` | { Number } The offset to write the Buffer to. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:583

___

### writeBufferNT

▸ **writeBufferNT**(`value`, `offset?`): `SmartBuffer`

Writes a null-terminated Buffer.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `Buffer` | { Buffer } The Buffer to write. |
| `offset?` | `number` | { Number } The offset to write the Buffer to. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeBufferNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:607

___

### writeDoubleBE

▸ **writeDoubleBE**(`value`, `offset?`): `SmartBuffer`

Writes a DoubleBE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeDoubleBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:472

___

### writeDoubleLE

▸ **writeDoubleLE**(`value`, `offset?`): `SmartBuffer`

Writes a DoubleLE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeDoubleLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:490

___

### writeFloatBE

▸ **writeFloatBE**(`value`, `offset?`): `SmartBuffer`

Writes a FloatBE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeFloatBE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:422

___

### writeFloatLE

▸ **writeFloatLE**(`value`, `offset?`): `SmartBuffer`

Writes a FloatLE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeFloatLE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:440

___

### writeInt16BE

▸ **writeInt16BE**(`value`, `offset?`): `SmartBuffer`

Writes an Int16BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:125

___

### writeInt16LE

▸ **writeInt16LE**(`value`, `offset?`): `SmartBuffer`

Writes an Int16LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:143

___

### writeInt32BE

▸ **writeInt32BE**(`value`, `offset?`): `SmartBuffer`

Writes an Int32BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:161

___

### writeInt32LE

▸ **writeInt32LE**(`value`, `offset?`): `SmartBuffer`

Writes an Int32LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:179

___

### writeInt8

▸ **writeInt8**(`value`, `offset?`): `SmartBuffer`

Writes an Int8 value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:107

___

### writeString

▸ **writeString**(`value`, `arg2?`, `encoding?`): `SmartBuffer`

Writes a String

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | { String } The String value to write. |
| `arg2?` | `number` \| `BufferEncoding` | { Number \| String } The offset to write the string at, or the BufferEncoding to use. |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeString

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:529

___

### writeStringNT

▸ **writeStringNT**(`value`, `arg2?`, `encoding?`): `SmartBuffer`

Writes a null-terminated String.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `string` | { String } The String value to write. |
| `arg2?` | `number` \| `BufferEncoding` | { Number \| String } The offset to write the string to, or the BufferEncoding to use. |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for writing strings (defaults to instance encoding). |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeStringNT

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:557

___

### writeTwip

▸ **writeTwip**(`twip`): `void`

Writes "twip".

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `twip` | `number` | Twip number |

#### Returns

`void`

#### Defined in

[src/lib/buffer.ts:155](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L155)

___

### writeUInt16BE

▸ **writeUInt16BE**(`value`, `offset?`): `SmartBuffer`

Writes an UInt16BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeUInt16BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:300

___

### writeUInt16LE

▸ **writeUInt16LE**(`value`, `offset?`): `SmartBuffer`

Writes an UInt16LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeUInt16LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:318

___

### writeUInt32BE

▸ **writeUInt32BE**(`value`, `offset?`): `SmartBuffer`

Writes an UInt32BE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeUInt32BE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:336

___

### writeUInt32LE

▸ **writeUInt32LE**(`value`, `offset?`): `SmartBuffer`

Writes an UInt32LE value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeUInt32LE

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:354

___

### writeUInt8

▸ **writeUInt8**(`value`, `offset?`): `SmartBuffer`

Writes an UInt8 value to the current write position (or at optional offset).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `number` | { Number } The value to write. |
| `offset?` | `number` | { Number } The offset to write the value at. |

#### Returns

`SmartBuffer`

this

#### Inherited from

SmartBuffer.writeUInt8

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:282

___

### fromBuffer

▸ `Static` **fromBuffer**(`buff`, `encoding?`): `SmartBuffer`

Creates a new SmartBuffer instance with the provided Buffer and optional encoding.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `buff` | `Buffer` | - |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for strings. |

#### Returns

`SmartBuffer`

#### Inherited from

SmartBuffer.fromBuffer

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:39

___

### fromOptions

▸ `Static` **fromOptions**(`options`): `SmartBuffer`

Creates a new SmartBuffer instance with the provided SmartBufferOptions options.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `SmartBufferOptions` | { SmartBufferOptions } The options to use when creating the SmartBuffer instance. |

#### Returns

`SmartBuffer`

#### Inherited from

SmartBuffer.fromOptions

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:45

___

### fromSc

▸ `Static` **fromSc**(`path`): [[`ScBuffer`](../wiki/ScBuffer), `COMPRESSION`]

Reads a file and decompresses it if necessary.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to file |

#### Returns

[[`ScBuffer`](../wiki/ScBuffer), `COMPRESSION`]

Buffer with file ready to read

#### Defined in

[src/lib/buffer.ts:75](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L75)

___

### fromSize

▸ `Static` **fromSize**(`size`, `encoding?`): `SmartBuffer`

Creates a new SmartBuffer instance with the provided internal Buffer size and optional encoding.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `size` | `number` | { Number } The size of the internal Buffer. |
| `encoding?` | `BufferEncoding` | { String } The BufferEncoding to use for strings. |

#### Returns

`SmartBuffer`

#### Inherited from

SmartBuffer.fromSize

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:30

___

### isSmartBufferOptions

▸ `Static` **isSmartBufferOptions**(`options`): options is SmartBufferOptions

Type checking function that determines if an object is a SmartBufferOptions object.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `SmartBufferOptions` |

#### Returns

options is SmartBufferOptions

#### Inherited from

SmartBuffer.isSmartBufferOptions

#### Defined in

node_modules/smart-buffer/typings/smartbuffer.d.ts:49

___

### toSc

▸ `Static` **toSc**(`path`, `buffer`, `compressionMethod`): `void`

Writes files depending on selected compression.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Path to file to be written |
| `buffer` | [`ScBuffer`](../wiki/ScBuffer) | Binary buffer |
| `compressionMethod` | [`COMPRESSION`](../wiki/COMPRESSION) | Compression method |

#### Returns

`void`

#### Defined in

[src/lib/buffer.ts:30](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L30)
