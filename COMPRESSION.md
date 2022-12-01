# Enumeration: COMPRESSION

List of all compression methods.

## Table of contents

### Enumeration Members

- [FAST\_LZMA](../wiki/COMPRESSION#fast_lzma)
- [LZMA](../wiki/COMPRESSION#lzma)
- [NONE](../wiki/COMPRESSION#none)
- [ZSTD](../wiki/COMPRESSION#zstd)

## Enumeration Members

### FAST\_LZMA

• **FAST\_LZMA** = ``2``

Faster but file slightly larger.

#### Defined in

[lib/buffer.ts:53](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L53)

___

### LZMA

• **LZMA** = ``1``

Slower but compresses better.

#### Defined in

[lib/buffer.ts:48](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L48)

___

### NONE

• **NONE** = ``0``

Use only for debugging, the game will crash with this compression type.

#### Defined in

[lib/buffer.ts:43](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L43)

___

### ZSTD

• **ZSTD** = ``3``

Zstd offers much faster decompression and stronger compression

#### Defined in

[lib/buffer.ts:58](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/buffer.ts#L58)
