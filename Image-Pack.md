An **image pack** is a bundling format for one or more sprite images that can each be in a variety of raw or bitmap formats. These are found extensively in the main filesystem, which means they are usually compressed by the filesystem itself.

The images in an image pack are often closely related; the faces of a dice block, for example, are all in one pack.

## Structure

The structure is a header followed by the contiguous image data.

### Header

| Offset | Description |
| :----- | :---------- |
| `0x0`  | `u32 entry_offset` of the first `ImgPackEntry` |
| `0x4`  | `u32 unknown_offset` (only used when multiple images are present) |
| `0x8`  | `u32 images_offset`. Offset to the start of the first image data (redundant) |
| `0xC`  | `u32 palette_offset`. Points to EOF if no palette. |
| `0x10` | `u16 image_count` |
| `0x12` | `u16 unknown` (palette presence bool?) |
| `0x14` | `u16 total_width` of all images combined |
| `0x16` | `u16 total_height` of all images combined |
| `0x18` | `u8 unknown` |
| `0x19` | `u8 bits_per_pixel` (of the data before applying palette) |
| `0x1A` | `u8 palette_count` |
| `0x1B - 0x1F` | unknown (padding?) |

### Entries

Following the header is a series of structures that describe each image. There are `image_count` of the structures.

| Offset | Description |
| :----- | :---------- |
| `0x0`  | `u32 image_start_offset` |
| `0x4`  | `u16 image_width` |
| `0x6`  | `u16 image_height` |
| `0x8`  | `u16 unknown1` (origin offset?) |
| `0x10`  | `u16 unknown2` (origin offset?) |

The unknowns are usually smaller than the width and height. One thought is they may be related to positioning of the image.

### Unknown data

There is a segment of unknown data sometimes, usually when multiple images are present. This follows the entries if it exists and is pointed to by `unknown_offset`.

### Raw data

The image data itself comes next, although it could in practice be anywhere due to the flexibility offered by all the offsets used in this structure.

### Palette data

If a palette is present, the `palette_offset` will not point to the start of the palette data. The palette seems to always be 16 bit RGBA5551 colors. There may be ways to determine the length / count from the header, but for now PartyPlanner64 just assumes the palette goes until the end of the data.
