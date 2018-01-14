An **image pack** is a bundling format for one or more sprite images that can each be in a variety of raw or bitmap formats. These are found extensively in the main filesystem, which means they are usually compressed by the filesystem itself.

The images in an image pack are often closely related; the faces of a dice block, for example, are all in one pack. The format also includes timing data when multiple images are present.

## Structure

The structure is a header followed by the contiguous image data.

### Header

| Offset | Description |
| :----- | :---------- |
| `0x0`  | `u32 entry_offset` of the first `ImgPackEntry` |
| `0x4`  | `u32 timing_offset` |
| `0x8`  | `u32 images_offset`. Offset to the start of the first image data (redundant) |
| `0xC`  | `u32 palette_offset`. Points to EOF if no palette. |
| `0x10` | `u16 image_count` |
| `0x12` | `u16 timing_count` |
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
| `0x8`  | `s16 origin_x` |
| `0x10`  | `s16 origin_y` |

The origin values are usually half of the width/height (center of the image) and are used as the reference point for transformations.

### Timing data

The timing data starts with a total of `timing_count` offsets, which point to data like the following.

    struct TimingData {
        u16 entry_count;
        TimingEntry entries[entry_count];
    }

    struct TimingEntry {
        u16 image_index;
        s16 mystery; // Related to timing, can be -1
        u24 mystery; // Zeroes?
    }

### Raw data

The image data itself comes next, although it could in practice be anywhere due to the flexibility offered by all the offsets used in this structure.

### Palette data

If a palette is present, the `palette_offset` will not point to the start of the palette data. The palette seems to always be 16 bit RGBA5551 colors. There may be ways to determine the length / count from the header, but for now PartyPlanner64 just assumes the palette goes until the end of the data.
