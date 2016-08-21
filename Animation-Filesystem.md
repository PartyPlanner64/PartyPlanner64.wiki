The animation filesystem is a sparse tree of image tiles that are used for simple animated effects on boards. This is present in Mario Party 2.

## Overview

Mario Party 2 has subtle animations that occur on most of the main board backgrounds. Given how the board background is made up of separate tile images, it makes sense that the animations are performed by replacing specific tiles with tiles that have the changes applied. The game simply applies and removes the animation tiles continuously on a timer.

The tiles that are stored in this filesystem are not HVQ, but instead compression type 3. Tiles in the HVQ filesystem that get replaced by animation tiles are also stored with this compression type. This might have to do with performance, since the tiles are read and replaced very frequently as part of the animation.

I use the following terminology for the animations:
- **Set**: This is the collection of set entries for a board. There is one set per board that supports animations.
- **Set Entry**: Within a set, there are one or more set entries. These are a collection of tiles that get applied to the board background at the same time. The stock boards all have a single set entry, with the exception of Western Land, which has two set entries.
- **Tile**: An image that replaces one of the main background tiles to create the animated effect.

For example, the Western Land *set* has two *set entries* that contain separate collections of *tiles* that are applied to create the animations. (Without looking very closely, I guess Western Land simply has two set entries so that the effect is not obviously an "on/off" tile replacement, especially for things like the windmill.)

### Set Table

Sets are just the container for set entry tables, so they are very simple offset tables.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 set_count` |
| `0x4`          | `u32 offsets[set_count + 1]` to set entry tables |

There is an extra offset that just points to the bottom.

### Set Entry Table

A set is really just a Set Entry Table because it is composed of set entries. This structure is essentially the same as a set table; just a plain offset table to set entries.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 set_entry_count` |
| `0x4`          | `u32 offsets[set_entry_count]` to set entries |

There is no extra offset at this layer.

### Set Entry

This is a offset table to image tiles.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 tile_count` |
| `0x4`          | `u32 offsets[tile_count + 1]` to tiles |

The extra offset returns at this layer.

### Tile

There is a small header that precedes the compressed tile contents. Since this is a sparse listing of only tiles that are different than the main background, the most interesting piece is the `tile_index` that tells the game what main background tile is being replaced.

| Offset         | Description    |
| :------------- | :------------- |
| `0x0`          | `u32 tile_index` |
| `0x4`          | `u32 compression_type` (always 3) |
| `0x8`          | `u32 decompressed_size` (always 0x1800) |
| `0xC`          | `u8 compressed_data[]` |

## Implementation

PartyPlanner64 doesn't expose the tile details to the user, so animations are specified by having the user create a separate version of the full background. A tile diff is done when overwriting the board, and only resulting tiles that have changed are written to the original board's animation set.

In practice, the original game was conservative in how many tiles are actually in a set entry, and how dispersed they are across the board. Experimentation shows that the game cannot replace all the tiles without black flickering. Since it is not clear what exactly the limitation is, PP64 will not restrict the user on the complexity of their animations.

If the user does not specify an animation, PP64 just sets the set entry count to 0 for the original board's set (and clears the set entries), and the game  works fine without doing any animations.
