These are some notes on the game's APIs for displaying text boxes to the user.

## Mario Party 1

> These details were first shown to me by @gamemasterplc

The game has a notion of receiving a "window handle" which you can populate with a string, wait for user confirmation, and then dispose of.

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.

## Mario Party 3

A message box is shown by calling `0x800EC8EC` (MP3 USA) with the following signature:

    ShowMessage(character_index, str, args...)

The `character_index` allows you to specify a character's image to appear inside the message box, indicating the character that is speaking. There are several possible values:

| Index | Character |
|:----- |:--------- |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |
| `0x` | |

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.