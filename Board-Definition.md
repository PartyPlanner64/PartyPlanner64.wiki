A **board definition** file is one of the (few) imperative data structures that define the structure of a board. Each board has one of these files, which defines the placement and types of spaces, and how the spaces connect in _chains_.

These are found grouped together in the main filesystem under directory 10. There are definition files for the main boards, training board, Mini-Game Stadium, and the Mini-Game Island locations for Mario Party 1, for example.

## Structure

The format is mostly consistent between games 1-3, but 2 onward made a small improvement to the header to reduce redundancy. The space types available also vary between releases.

### Mario Party 1 Header

| Offset | Description |
| :-----------| :------------- |
| `0x0`       | `u16 space_count` |
| `0x4`       | `u16 chain_count` |
| `0x6`       | `u16 spaces_offset` |
| `0xA`       | `u16 chains_offset` |

There are duplicate/unused values in the bytes that are not mentioned.

### Mario Party 2 - 3 Header

| Offset | Description |
| :-----------| :------------- |
| `0x0`       | `u16 space_count` |
| `0x2`       | `u16 chain_count` |
| `0x4`       | `u16 spaces_offset` |
| `0x6`       | `u16 chains_offset` |

### Spaces

Starting at the `spaces_offset`, there are `space_count` entries of the following structure.

    struct SpaceEntry {
      u32 type;
      float32 x;
      float32 z;
      float32 y;
    }

The `type` varies based on the game, and in practice can be though of as a `u8`.

The coordinates are with respect to the dead center of the board, and do not align with the board background. They are in a pre-transformed state as if you are looking at the board environment from directly overhead, and the game transforms them to match the perceived perspective of the background image. (Spaces towards the bottom shift to the vertical edges of the screen, spaces towards the top shift closer to the center.)

#### Space Types

Each game has a unique set of values (an enum basically) that represent each type of space that can appear on a board. PartyPlanner64 unifies these into a single enum in its board representation.

##### Mario Party 1 Space Types

| Type   | Description |
| :----- | :-------------- |
| `0x0`  | Invisible space |
| `0x1`  | Blue space |
| `0x2`  | Red space |
| `0x3`  | Mini-Game space |
| `0x4`  | Happening space |
| `0x5`  | Star space |
| `0x6`  | Chance space |
| `0x7`  | Start space |
| `0x8`  | Mushroom space |
| `0x9`  | Bowser space |

> In Mini-Game Island and its equivalents, the spaces types are interpreted differently.

##### Mario Party 2 Space Types

| Type   | Description |
| :----- | :-------------- |
| `0x0`  | Start/Invisible space |
| `0x1`  | Blue space |
| `0x2`  | Red space |
| `0x3`  | Invisible space |
| `0x4`  | Happening space |
| `0x5`  | Chance space |
| `0x6`  | Item space |
| `0x7`  | Bank space |
| `0x8`  | Invisible space |
| `0x9`  | Battle space |
| `0xC`  | Bowser space |
| `0xD`  | Arrow space |
| `0xE`  | Star space |
| `0xF`  | Black Star space |
| `0x10` | Toad space |
| `0x11` | Baby Bowser space |

> Mario Party 2 and 3 space types have not been as extensively explored; there are unanswered questions (start space is not always unique, why are there multiple invisible entries and empty entries).

##### Mario Party 3 Space Types

###### Normal

| Type   | Description |
| :----- | :-------------- |
| `0x0`  | Start/Invisible space |
| `0x1`  | Blue space |
| `0x2`  | Red space |
| `0x3`  | Invisible space |
| `0x4`  | Happening space |
| `0x5`  | Chance space |
| `0x6`  | Item space |
| `0x7`  | Bank space |
| `0x8`  | Invisible space |
| `0x9`  | Battle space |
| `0xC`  | Bowser space |
| `0xE`  | Star space |
| `0xF`  | Game Guy space |

###### Duel

| Type   | Description |
| :----- | :-------------- |
| `0x0`  | Invisible space |
| `0x1`  | Invisible space |
| `0x2`  | Happening space |
| `0x3`  | Game Guy space |
| `0x4`  | Invisible space |
| `0x5`  | Reverse space |
| `0x6`  | Basic space |
| `0x7`  | Red Team Start space |
| `0x8`  | Mini-Game space |
| `0x9`  | Blue Team Start space |
| `0xA`  | Power-Up space |

### Chains

Starting at the `chains_offset`, there are `chain_count` 16-bit offsets to each chain entry. A chain has the following structure.

    struct ChainEntry {
      u16 link_count;
      u16 links[link_count];
    }

Each of the "links" is just an index of a particular space in the space entries. A chain is a straight segment of the board where no branching occurs.
