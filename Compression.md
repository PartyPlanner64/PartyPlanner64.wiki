The N64 titles employ more than one variety of run length **compression** in the main filesystem (and occasionally elsewhere) to reduce the size of the ROM file.

## Compression Type 1

All 3 titles use this compression format, and it is the exclusive format used in Mario Party 1.

It is similar to LZSS, and uses a 1KB circular buffer when referencing offsets. Like yaz0 compression, there are code bytes for every 8 "chunks," though these are read from right to left (0x01 to 0x80).

When a `0` code bit is encountered, the next two bytes in the input are read as offset and length pairs into the sliding window. When a `1` bit is encountered, the next byte is copied directly.

      Byte 1    Byte 2
    [oooooooo][oollllll]

The two offset bits within `Byte 2` are masked and shifted such that they become the most significant bits. The length is found by adding the value of `MIN_MATCH_LEN`, in this case, `3`.
Notably, the circular buffer begins filling not at zero, but at a position roughly 90% of the way through, `WINDOW_START = 0x3BE`.

## Compression Type 2

This compression algorithm was introduced in Mario Party 2, and is very similar to yaz0. It uses word sized groups of code bits rather than a single byte, and reads them in the same left to right order as yaz0. The interpretation of the bytes when a code bit is `0` is also the same as yaz0.

      Byte 1    Byte 2       [Byte 3 when l = 0]
    [lllldddd][dddddddd]   [llllllll]

The values of length and lookback distance are simply split apart and used. The special case when `length == 0` in yaz0 also applies, where a third byte is read as the value of length and `0x12` is added. When the lookback distance is farther than the start (out of bounds), `0`s are inserted.

## Compression Type 3

This compression type appears to be the same as type 2. It is never used in the main filesystem; it is only used in the HVQ filesystem and Animation filesystem for image tiles that are part of animations.

## Compression Type 4

Mario Party 3 is the only title to include this compression format.

It appears to also be the same as compression type 2. It may be that the decompression implementations differ slightly. Perhaps one uses a sliding window (which I have observed that 4 does) and the others do not (which I haven't observed).

## Compression Type 5

Mario Party 3 is the only title to include this compression format.

This is mostly a run-length encoding. The algorithm can be pretty simply described:

1. Read a byte

2. If the byte has the sign bit (byte & 0x80), then get rid of the sign bit and use that to count and copy in that many bytes.

3. If there is no sign bit, use the byte to count and repeat the next byte for that many times.

4. Repeat until decompressed size reached.

Typically this is used when there are a lot of zeroes or repeated single values, like in some images.
