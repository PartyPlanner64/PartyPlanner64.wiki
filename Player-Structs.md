The Mario Party games internally have a struct that holds data about each player. Since the game frequently reads into these structs, some notes are kept here about them.

## Mario Party 1

## Mario Party 2

| Offset      | Description |
| ----------- | ----------- |
| `0`         | `u8`       |
| `1`         | `u8` CPU difficulty  |
| `2`         | `u8` Player controller number |
| `3`         | `u8` Character |
| `4`         | `u8` Flags? `value & 1 == Player is CPU` |
| `10 (0x0A)` | `u16` Coin count |
| `14 (0x0E)` | `u8` Star count |
| `15 (0x0F)` | `u8` Current chain index |
| `16 (0x10)` | `u8` Current space index |
| `17 (0x11)` | `u8` Next chain index |
| `18 (0x12)` | `u8` Next space index |
| `19 (0x13)` | `u8` (chain index?)  |
| `20 (0x14)` | `u8` (space index?)  |
| `21 (0x15)` | `u8` (chain index?)  |
| `22 (0x16)` | `u8` (space index?)  |
| `23 (0x17)` | `u8` Flags  |
| `24 (0x18)` | `u8` Item 1  |
| `25 (0x19)` | `u8` Item 2  |
| `26 (0x1A)` | `u8` Item 3  |
| `36 (0x24)` | `u32`  |

## Mario Party 3

| Offset      | Description |
| ----------- | ----------- |
| `0`         | `u8`       |
| `1`         | `u8` CPU difficulty  |
| `2`         | `u8` Player controller number |
| `3`         | `u8` Character |
| `4`         | `u8` Flags? `value & 1 == Player is CPU` |
| `10 (0x0A)` | `u16` Coin count |
| `14 (0x0E)` | `u8` Star count |
| `15 (0x0F)` | `u8` Current chain index |
| `16 (0x10)` | `u8` Current space index |
| `17 (0x11)` | `u8` Next chain index |
| `18 (0x12)` | `u8` Next space index |
| `19 (0x13)` | `u8` (chain index?)  |
| `20 (0x14)` | `u8` (space index?)  |
| `21 (0x15)` | `u8` (chain index?)  |
| `22 (0x16)` | `u8` (space index?)  |
| `23 (0x17)` | `u8` Flags  |
| `24 (0x18)` | `u8` Item 1  |
| `25 (0x19)` | `u8` Item 2  |
| `26 (0x1A)` | `u8` Item 3  |
| `36 (0x24)` | `u32`  |