The **HVQ image format** is based on proprietary hybrid vector quantization compression created by Hudson. Based on the technology used, it is probably similar to JPEG. Being proprietary, there is no source code available.

Mario Party 1 has one kind of HVQ, and 2 and 3 have a slightly different (more complicated?) flavor of HVQ.

## What do we know?

PartyPlanner64 does not implement HVQ decoding or encoding. New backgrounds are written raw to the ROM.
* Mario Party 1 game code is patched to skip HVQ decoding if it detects a non-HVQ image.
* Mario Party 2 and 3 do not need this patch, they can already read raw images.

There are one or more similar [patents](http://www.google.com/patents/US6714687) describing the file format, which give somewhat of an overview.

Some of the leaked N64 SDKs include the compiled HVQ libraries and some documentation, but, at least for Mario Party 1, this documentation is different (newer?) and does not exactly match the header format seen in the game.

The start of the HVQ decoding method begins at the following RAM offsets:

| Game     | Offset    |
| :------------- | :------------- |
| Mario Party 1 (U) | `0x8004A3A4`   |

> I don't remember the others but they should be easy to hunt down.

The `JAL` at this address is called with 3 arguments; the two important ones are an offset to the HVQ file and an offset to where it should be decoded. (Third may be important but is a mystery.) PartyPlanner64 hooks in at this instruction.

With this knowledge, it is certainly possible to make an effort to reverse the format, but the time investment is prohibitive. If PartyPlanner64 had an HVQ decoding implementation, we would be one step closer to an accurate board viewer, and with an encoding implementation, we could remove the need to use an Expansion Pak.

### HVQ Metadata

The first "file" in a set of HVQ tiles is a bit of metadata that describes how the camera should be set up.

    struct HVQMetadata {
      u32 tile_width;
      u32 tile_height;
      u32 tile_count_x; // or y?
      u32 tile_count_y; // or x?

      f32 fov;
      f32 unknown;

      f32 camera_eye_position_x;
      f32 camera_eye_position_z;
      f32 camera_eye_position_y;

      f32 lookat_point_x;
      f32 lookat_point_z;
      f32 lookat_point_y;

      f32 camera_up_vector_x;
      f32 camera_up_vector_z;
      f32 camera_up_vector_y;
    }

_Credit @gamemasterplc for the camera-related struct details._

### HVQ 2.0 File format

**HVQ 2.0** is listed in the header of all Mario Party 1 HVQ files. This version number is interestingly lower than the one in the (presumably newer) leaked SDKs.

| Offset | Description    |
| :------------- | :------------- |
| `0x0`  | `"HVQ 2.0"` + zero padding  |
| `0x10` | `u16 image_width` (px) |
| `0x12` | `u16 image_height` (px) |
| `0x14` | `u32 unknown` |
| `0x18` | `u32 unknown` |
| `0x1C` | `u8 unknown` |
| `0x1D` | `u8 unknown` |
| `0x1E` | `u8 unknown` |
| `0x1F` | `u8 unknown` |
| `0x20` | `u32 chunk_offsets[16]` |

The header is followed by the _chunks_, which are just blobs of data that the header points to. Each chunk is a `u32 chunk_length` followed by the chunk contents.

A preliminary reversing attempt revealed the following about the chunks. Presumably, some other chunks are decoded using these Huffman Trees (the patent also mentions this briefly).

| Chunk Number     | Description  |
| :------------- | :------------- |
| 0       | Huffman Tree       |
| 2       | Huffman Tree       |
| 4       | Huffman Tree       |
| 10      | Huffman Tree       |

The Huffman trees are constructed from the bits of the chunk data in the following manner:
* Next bit is `1`: We are at a branch in the tree; recurse.
* Next bit is `0`: We are at a leaf node; read the next 8 bits as the node value.

### HVQ-MPS 1.1

This format was introduced in Mario Party 2 and is also used in Mario Party 3.

### HVQS

This format is also introduced and used in Mario Party 2 - 3.

It seems as if there is one HVQ-MPS 1.1 followed by a lot of HVQS for each background. Perhaps the HVQ-MPS is some sort of "parent" compressed file and the HVQS share some of the parent data?
