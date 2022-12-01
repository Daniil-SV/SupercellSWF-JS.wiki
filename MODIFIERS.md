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

Means that next object in frame is a "Mask layer".

#### Defined in

[lib/movie_clip/modifier.ts:15](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L15)

___

### MASKED

• **MASKED** = ``1``

Means that all next objects in frame will be masked by previous "mask layer".

#### Defined in

[lib/movie_clip/modifier.ts:20](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L20)

___

### UNMASKED

• **UNMASKED** = ``2``

Means that all next objects in frame will not be masked.

#### Defined in

[lib/movie_clip/modifier.ts:25](https://github.com/Daniil-SV/SC/blob/a11ad3e/src/lib/movie_clip/modifier.ts#L25)
