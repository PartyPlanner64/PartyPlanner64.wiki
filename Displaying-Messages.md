These are some notes on the game's APIs for displaying text boxes to the user.

## Mario Party 1

> These details were first shown to me by @gamemasterplc

The game has a notion of receiving a "window handle" which you can populate with a string, wait for user confirmation, and then dispose of.

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.

## Mario Party 2

A `character_index` parameter in message APIs lets you to specify a character's image to appear inside the message box, indicating the character that is speaking. There are several possible values:

| Index | Character |
|:----- |:--------- |
| `0xFFFF` (-1) | None |
| `0x0` | None |
| `0x1` | Koopa (Red) |
| `0x2` | Koopa (Green) |
| `0x3` | Toad |
| `0x4` | Bowser |
| `0x5` | Koopa Kid / Baby Bowser |
| `0x6` | Goomba |
| `0x7` | Boo |
| `0x8` | Steamer (The locomotive with a mustache) |
| `0x9` | Skeleton Key (Black background) |
| `0xA` | Picker (Black background. Unused item, is a floating arrow with eyes, would let you pick the minigame of your choice if it was kept) |
| `0xB` | Mushroom |
| `0xC` | Golden Mushroom |
| `0xD` | Plunder Chest |
| `0xE` | Bowser Bomb |
| `0xF` | Dueling Glove |
| `0x10` | Warp Block |
| `0x11` | Boo Bell |
| `0x12` | Bowser Suit |
| `0x13` | Magic Lamp |
| `0x14` | Skeleton Key (Transparent background) |
| `0x15` | Picker (Transparent background) |
| `0x16` | Wiggler (The one that hosts an hootenanny in Western Land) |
| `0x17` | Sushi (The pesky shark on blue spaces in Pirate Land) |
| `0x18` | Thwomp (The one that blocks your path in Pirate Land) |
| `0x19` | Snufit (The commander of the Snifit Patrol in Space Land) |
| `0x1A` | Bowser (Western Land outfit) |
| `0x1B` | Bowser (Pirate Land outfit) |
| `0x1C` | Shy Guy (The one running the Curse House in Mystery Land) |
| `0x1D` | Bob-omb Buddy (The alien in Mystery Land) |
| `0x1E` | Bowser (Space Land outfit) |
| `0x1F` | Baby Bowser Banker (The Koopa Kid running the bank in Bowser Land) |
| `0x20` | Baby Bowser Shopkeeper (The Koopa Kid running the shop in Bowser Land) |
| `0x21` | Metallic Blooper (The ride in Bowser Land) |
| `0x22` | Kamek (The seller of the Darkness Lamp in Horror Land) |
| `0x23` | Bowser (Mystery Land outfit) |
| `0x24` | Bowser (Horror Land outfit) |
| `0x25` | Bowser (Bowser Land outfit) |
| `0x26` | Big Mr. I (Warps you to another space in Horror Land) |
| `0x27` | Whomp (The one that blocks your path in Horror Land) |
| `0x28` | Big Boo (That giant Boo that steals from everyone in Horror Land) |
| `0x29` | Battle T. (A Toad that hosts the Mini-Game Stadium) |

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
| `0x19` | Toad |
| `0x1A` | Bob-Omb |
| `0x1B` | Boo |
| `0x1C` | Whomp |
| `0x1D` | Snifit |
| `0x1E` | Piranha Plant |
| `0x1F` | Chain Chomp |
| `0x20` | Thwomp |
| `0x21` | Mr. Blizzard |
| `0x22` | Bowser Jr. |
| `0x23` | Mushroom |
| `0x24` | Skeleton Key |
| `0x25` | Poison Mushroom |
| `0x26` | Reverse Mushroom |
| `0x27` | Cellular Shopper |
| `0x28` | Warp Block |
| `0x29` | Plunder Chest |
| `0x2A` | Bowser Phone |
| `0x2B` | Dueling Glove |
| `0x2C` | Lucky Lamp |
| `0x2D` | Golden Mushroom |
| `0x2E` | Boo Bell |
| `0x2F` | Boo Repellent |
| `0x30` | Bowser Suit |
| `0x31` | Magic Lamp |
| `0x32` | Item Bag |
| `0x33` | Koopa Kard |
| `0x34` | Barter Box |
| `0x35` | Game Guy Coin |
| `0x36` | Wacky Watch |
| `0x37` | Giant Mr. Blizzard |
| `0x38` | Skeleton Key |
| `0x39` | Angler Fish |
| `0x3A` | Blooper |
| `0x3B` | Sushi |
| `0x3C` | Jeanie |
| `0x3D` | Monty Mole |
| `0x3E` | Woody |
| `0x3F` | Warukio |

See the [events repository](https://github.com/PartyPlanner64/events) example of showing a message.