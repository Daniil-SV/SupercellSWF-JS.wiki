# Interface: ScBufferOptions

Object interface for constructing new ScBuffer instances.

## Table of contents

### Properties

- [buff](../wiki/ScBufferOptions#buff)
- [encoding](../wiki/ScBufferOptions#encoding)
- [isLittleEndian](../wiki/ScBufferOptions#islittleendian)
- [size](../wiki/ScBufferOptions#size)

## Properties

### buff

• **buff**: `Uint8Array` \| [`ScBuffer`](../wiki/ScBuffer) \| `Buffer`

If a Buffer is provided, this Buffer's value will be used as the internal Buffer.

#### Defined in

[lib/buffer.ts:33](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L33)

___

### encoding

• **encoding**: `BufferEncoding`

Buffer Encoding to use for reading/writing strings if one is not provided.

#### Defined in

[lib/buffer.ts:18](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L18)

___

### isLittleEndian

• **isLittleEndian**: `boolean`

Endianness in which Buffer will be read.

#### Defined in

[lib/buffer.ts:28](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L28)

___

### size

• **size**: `number`

The initial size of the internal Buffer.

#### Defined in

[lib/buffer.ts:23](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L23)
