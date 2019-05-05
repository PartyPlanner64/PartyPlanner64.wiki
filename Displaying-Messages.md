These are some notes on the game's APIs for displaying text boxes to the user.

## Mario Party 1

> These details were first shown to me by @gamemasterplc

The game has a notion of receiving a "window handle" which you can populate with a string, wait for user confirmation, and then dispose of.

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.

## Mario Party 3

A message box is shown by calling `0x800EC8EC` (MP3 USA) with the following signature:

    ShowMessage(character_index, str, args...)

`str` can be a 16-bit value that describes the "directory" and index of a string (`0xDDII`). It can also be an absolute RAM address of a string. The same goes for the `args`, which will be inserted into the string at particular "string format" locations.

The `character_index` allows you to specify a character's image to appear inside the message box, indicating the character that is speaking. There are several possible values:

| Index | Character |
|:----- |:--------- |
| `0xFFFF` (-1) | None |
| `0x0` | None, but leaves space |
| `0x1` | Red Koopa |
| `0x2` | Green Koopa (from Bank) |
| `0x3` | Toad |
| `0x4` | Bowser |
| `0x5` | Baby Bowser |
| `0x6` | Goomba |
| `0x7` | Boo |
| `0x8` | Thwomp (Blue) |
| `0x9` | Snufit |
| `0xA` | Game Guy |
| `0xB` | Red Bob-omb |
| `0xC` | Whomp (Gray) |
| `0xD` | Toad with red body / green head |
| `0xE` | Blue pipe |
| `0xF` | (?) pipe |
| `0x10` | (?) pipe |
| `0x11` | (?) pipe |
| `0x12` | (?) pipe |
| `0x13` | (?) Green thing |
| `0x14` | (?) Yellow thing |
| `0x15` | Tumble |
| `0x16` | Millennium Star |
| `0x17` | Koopa (Green) |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |
| `0x18` | Goomba |

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.