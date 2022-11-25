# Enumeration: MODIFIERS

Contains types of all currently known modifiers.
 Works when it is in binds and in current frame.

## Table of contents

### Enumeration Members

- [MASK](../wiki/MODIFIERS#mask)
- [MASKED](../wiki/MODIFIERS#masked)
- [UNMASKED](../wiki/MODIFIERS#unmasked)

## Enumeration Members

### MASK

• **MASK** = ``0``

Means that next object in frame is a "Mask layer"

#### Defined in

[src/lib/movie_clip/modifier.ts:12](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L12)

___

### MASKED

• **MASKED** = ``1``

Means that all next objects in frame will be masked by previous "mask layer"

#### Defined in

[src/lib/movie_clip/modifier.ts:14](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L14)

___

### UNMASKED

• **UNMASKED** = ``2``

Means that all next objects in frame will not be masked

#### Defined in

[src/lib/movie_clip/modifier.ts:16](https://github.com/Daniil-SV/SC/blob/04f0c4a/src/lib/movie_clip/modifier.ts#L16)
