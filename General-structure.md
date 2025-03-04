## Main parts

Every CSX file starts with the 64-byte header, followed by a number of sections. Each section is split into section header and section data.

All data types are stored in little endian, unless specified otherwise. Unverified information is put in *italics*.

## Header

1. Signature, 8 bytes. First 5 bytes are ASCII characters `Entis`, followed by hexadecimal values `1A 00 00`.
2. File identifier, 4 byte integer. Always set to -1 (with the semantic meaning "undefined").
3. Reserved for future use, 4 bytes. Always set to 0.
4. Class name descriptor, 48 bytes. First 18 bytes are ASCII characters `Cotopha Image file`, the remaining 30 bytes are set to 0.
5. Total length of all sections combined (in bytes), 4 byte integer.
6. Reserved for future use, 4 bytes. Always set to 0.

## Section header

1. Section name, 8 bytes. Determines how to interpret contents of section data. Any name consists of nonzero amount of ASCII Latin lowercase characters; if the amount is shorter than 8, the remainder is padded with Space (hexadecimal value `20`).
2. Total length of section data (in bytes), 4 byte integer.

## Section names

Possible names may include:  
`image   ` contains the bytecode.  
`function` features byte offset tables into the image (and associated function names, if any).  
`global  ` describes mutable global variables *that are saved and restored as part of game context*.  
`data    ` describes immutable static variables *that get reset on any given script run*.  
`conststr` contains an array of strings and arrays of 4 byte integers with unknown purpose. Strings in image section may refer to index into conststr array, as an optimization of sorts.  
`linkinf ` *has some sort of linkage information to dynamically link against Windows DLLs.*

The list is not exhaustive, and not any item has to appear in the csx, or in any particular order.

## Arrays

All arrays are parsed as follows:  
1. Length (in items), 4 bytes.
2. Length times: read an item (depends on item type).

## Strings

Strings are UTF-16LE without BOM. Strings are parsed as arrays of 2 byte integers.

There is one special case: when the length has value `0x80000000` (sign bit is set), the next value is a 4 byte integer, an index into conststr array, which contains an actual string. *The special case can only appear in image section.*

## Image

There should be a link to a separate article dedicated to bytecode structure...

## Function

Function consists of three arrays:

1. Prologue, array of offsets.
2. Epilogue, array of offsets.
3. Functions, array of pairs. A pair contains an offset and a name.

An offset is a 4 byte integer. A name is a string; it contains function name.  
Offsets are byte offsets from the start of the image; a function entry point (Enter instruction) is located at the specified offset.

*Prologue/Epilogue functions don't have a designated name stored in array, because they are special kind of functions under the same name. For prologue, it's `@Initialize`; for epilogue the name is unknown. Prologue functions are always placed at the end of object files produced by cos compiler, even if they're empty. Prologue functions should run before the start of script execution, epilogue ones after the end. The code outside of function scope gets placed into prologue.*

*Every instruction in the image is a part of a function, a prologue, or an epilogue. They all should be listed in this section.*

*Prologue, Epilogue are sorted by offset, while Functions are sorted by name.*

## Global and Data

Later...

## Linkinf

Linkinf contains four arrays of 4 byte integers. Assert that they're all empty (for now).
