The strings in the string filesystem have a special encoding, and can include fancy things like small icons and colors.

## Mario Party 1

The string format is mostly ASCII in that in can be easily identified and read, but most non-alphanumeric characters have been remapped.

The following describes the character encoding. The byte you would see in the ROM is on the left and the rendered character is in the middle. PartyPlanner64 has its own "universal" encoding for these strings, and this is found in the right column when different than normal ASCII.

| Encoded byte | Rendered character | PartyPlanner64 |
| :----------- | :----------------- | :------------- |
| `0x00` | Null byte       | |
| `0x01` | Begin black color      | |
| `0x02` | Begin default color    | |
| `0x03` | Begin red color        | |
| `0x04` | Begin purple color     | |
| `0x05` | Begin green color      | |
| `0x06` | Begin blue color    | |
| `0x07` | Begin yellow color        | |
| `0x08` | Begin white color     | |
| `0x09` | Begin seizure colors     | |
| `0x0A` | `\n`     | |
| `0x0B` | Feed old text away     | |
| `0x0C` | Indicates location the "selection pointer" can move to | |
| `0x0D` |      | |
| `0x0E` | `\t`     | |
| `0x0F` | _nothing_    | |
| `0x10` | `" "` (space)   | |
| `0x11` | Replaced with argument 1 in string format | |
| `0x12` | Replaced with argument 2 in string format | |
| `0x13` | Replaced with argument 3 in string format | |
| `0x14` | Replaced with argument 4 in string format | |
| `0x15` | Replaced with argument 5 in string format | |
| `0x16` | Replaced with argument 6 in string format | |
| `0x17 - 0x20` | _unknown / nothing_ | |
| `0x21` | A button icon | |
| `0x22` | B button icon | |
| `0x23` | C Up button icon | |
| `0x24` | C Right button icon | |
| `0x25` | C Left button icon | |
| `0x26` | C Down button icon | |
| `0x27` | Z button icon | |
| `0x28` | Analog stick icon | |
| `0x29` | Coin icon | |
| `0x2A` | Star icon | |
| `0x2B` | Start button icon | |
| `0x2C` | R button icon | |
| `0x2D - 0x2F` | _nothing_ | |
| `0x30 - 0x39` | `0 - 9` ASCII | |
| `0x3A` | Hollow coin icon | |
| `0x3B` | Hollow star icon | |
| `0x3C` | `+` (plus) | |
| `0x3D` | `-` (minus) | |
| `0x3E` | `×` (multiply)| |
| `0x3F` | `→` (right arrow) | |
| `0x40` | _nothing_ | |
| `0x41 - 0x5A` | `A - Z` ASCII | |
| `0x5B` | `”` (end double quote) | |
| `0x5C` | `'` (single quote) | |
| `0x5D` | `(` | |
| `0x5E` | `)` | |
| `0x5F` | `/` | |
| `0x60` | _nothing_ | |
| `0x61 - 0x7A` | `a - z` ASCII | |
| `0x7B` | `:` | |
| `0x80` | `"` (double quote) | |
| `0x81` | `°` (degree) | |
| `0x82` | `,` (comma) | |
| `0x83` | Upside down degree? | |
| `0x85` | `.` (period) | |
| `0xC0` | `“` (start double quote) | |
| `0xC1` | `”` (end double quote) | |
| `0xC2` | `!` | |
| `0xC3` | `?` | |
| `0xFF` | Show prompt to continue arrow | |

## Mario Party 2

Mostly the same (details need to be added).

## Mario Party 3

| Encoded byte | Rendered character | PartyPlanner64 |
| :----------- | :----------------- | :------------- |
| `0x00` | Null byte       | |
| `0x01` | Begin black color      | |
| `0x02` | Begin default color    | |
| `0x03` | Begin red color        | |
| `0x04` | Begin purple color     | |
| `0x05` | Begin green color      | |
| `0x06` | Begin blue color    | |
| `0x07` | Begin yellow color        | |
| `0x08` | Begin white color     | |
| `0x09` | Begin seizure colors     | |
| `0x0A` | `\n`     | |
| `0x0B` | Feed old text away     | |
| `0x0C` | Choice Start (for pointer selection) | |
| `0x0D` | Choice End (for pointer selection) | |
| `0x0E` | `\t`     | |
| `0x0F` | Start black outline on text    | |
| `0x10` | `" "` (space)   | |
| `0x11` | Replaced with argument 1 in string format | |
| `0x12` | Replaced with argument 2 in string format | |
| `0x13` | Replaced with argument 3 in string format | |
| `0x14` | Replaced with argument 4 in string format | |
| `0x15` | Replaced with argument 5 in string format | |
| `0x16` | End black outline on text | |
| `0x17 - 0x18` | _unknown / nothing_ | |
| `0x19` | End color | |
| `0x1A` | Tab | |
| `0x1B - 0x20` | _unknown / nothing_ | |
| `0x21` | A button icon | |
| `0x22` | B button icon | |
| `0x23` | C Up button icon | |
| `0x24` | C Right button icon | |
| `0x25` | C Left button icon | |
| `0x26` | C Down button icon | |
| `0x27` | Z button icon | |
| `0x28` | Analog stick icon | |
| `0x29` | Coin icon | |
| `0x2A` | Star icon | |
| `0x2B` | Start button icon | |
| `0x2C` | R button icon | |
| `0x2D - 0x2F` | _nothing_ | |
| `0x30 - 0x39` | `0 - 9` ASCII | |
| `0x3A` | Hollow coin icon | |
| `0x3B` | Hollow star icon | |
| `0x3C` | `+` (plus) | |
| `0x3D` | `-` (minus) | |
| `0x3E` | `×` (multiply)| |
| `0x3F` | `→` (right arrow) | |
| `0x40` | _nothing_ | |
| `0x41 - 0x5A` | `A - Z` ASCII | |
| `0x5B` | `”` (end double quote) | |
| `0x5C` | `'` (single quote) | |
| `0x5D` | `(` | |
| `0x5E` | `)` | |
| `0x5F` | `/` | |
| `0x60` | _nothing_ | |
| `0x61 - 0x7A` | `a - z` ASCII | |
| `0x7B` | `:` | |
| `0x7C` | `%` | |
| `0x7D` | `•` | |
| `0x7E` | `&` | |
| `0x80` | `"` (double quote) | |
| `0x81` | `°` (degree) | |
| `0x82` | `,` (comma) | |
| `0x83` | Upside down degree? | |
| `0x84` | Upside down _ ? | |
| `0x85` | `.` (period) | |
| `0x86` | `_` | |
| `0x91` | `Ä` | |
| `0x92` | `Ö` | |
| `0x93` | `Ü` | |
| `0x94` | `ß` | |
| `0x95` | `À` | |
| `0x96` | `Á` | |
| `0x97` | `È` | |
| `0x98` | `É` | |
| `0x99` | `Í` | |
| `0x9A` | `Ì` | |
| `0x9B` | `Ó` | |
| `0x9C` | `Ò` | |
| `0x9D` | `Ú` | |
| `0x9E` | `Ù` | |
| `0x9F` | `Ñ` | |
| `0xA0` | `0` (larger than normal 0) | |
| `0xA1` | `1` (larger than normal 1) | |
| `0xA2` | `2` (larger than normal 2) | |
| `0xA3` | `3` (larger than normal 3) | |
| `0xA4` | `4` (larger than normal 4) | |
| `0xA5` | `5` (larger than normal 5) | |
| `0xA6` | `6` (larger than normal 6) | |
| `0xA7` | `7` (larger than normal 7) | |
| `0xA8` | `8` (larger than normal 8) | |
| `0xA9` | `9` (larger than normal 9) | |
| `0xC0` | `“` (start double quote) | |
| `0xC1` | `”` (end double quote) | |
| `0xC2` | `!` | |
| `0xC3` | `?` | |
| `0xC4` | `?!` | |
| `0xC5` | `!!` | |
| `0xC6` | `¡` | |
| `0xC7` | `¿` | |
| `0xD1` | `à` | |
| `0xD2` | `â` | |
| `0xD3` | `ä` | |
| `0xD4` | `ç` | |
| `0xD5` | `è` | |
| `0xD6` | `é` | |
| `0xD7` | `ê` | |
| `0xD8` | `ë` | |
| `0xD9` | `î` | |
| `0xDA` | `ï` | |
| `0xDB` | `ô` | |
| `0xDC` | `ö` | |
| `0xDD` | `ù` | |
| `0xDE` | `û` | |
| `0xDF` | `ü` | |
| `0xE0` | `á` | |
| `0xE1` | `ì` | |
| `0xE2` | `í` | |
| `0xE3` | `ò` | |
| `0xE4` | `ó` | |
| `0xE5` | `ú` | |
| `0xE6` | `ñ` | |
| `0xFE` | `...` | |
| `0xFF` | Show prompt to continue arrow | |
