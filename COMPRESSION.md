# Enumeration: COMPRESSION

List of all compression methods.

## Table of contents

### Enumeration Members

- [FAST\_LZMA](../wiki/COMPRESSION#fast_lzma)
- [LZMA](../wiki/COMPRESSION#lzma)
- [NONE](../wiki/COMPRESSION#none)

## Enumeration Members

### FAST\_LZMA

• **FAST\_LZMA** = ``2``

faster but file slightly larger

#### Defined in

[src/lib/buffer.ts:17](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L17)

___

### LZMA

• **LZMA** = ``1``

slower but compresses better

#### Defined in

[src/lib/buffer.ts:15](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L15)

___

### NONE

• **NONE** = ``0``

Use only for debugging, the game will crash with this compression type

#### Defined in

[src/lib/buffer.ts:13](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/buffer.ts#L13)
