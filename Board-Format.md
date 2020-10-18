PartyPlanner64 works with a universal **board format**, and supports exporting and importing this format. This is different from the board definition, which is the format the games use internally.

## Specification

The board format is essentially a JSON object with a specific structure and properties.

> Expect this to change over time and be refined as the editor is developed.

`{`

`name`: Name of the board (`MPString`)

`description`: Description of the board (`MPString`)

`game`: Game version being targeted (`Number`, `1`, `2`, or `3`)

`type`: Type of board (`"NORMAL"` or `"DUEL"`)

`difficulty`: Difficulty of the board (`Number`)

`audioType`: What type of background music is used by this board.

| Value | Description |
| :------------- | :------------- |
| `0` | In-game music is used. Implies `audioIndex` must be set. |
| `1` | Custom MIDI music is used. Implies `audioData` must be set. |

`audioIndex`: Index of the audio track to play during board play (`Number`)

`audioData`: An object containing several properties describing the background music audio (`Object`)

| Property | Description |
| :------- | :------------- |
| `name` | Original file name of the audio file that was uploaded. This is mostly for informational purposes. |
| `data` | A Data URI containing a midi file. |
| `soundbankIndex` | Soundbank index to use with the midi file. |

`bg`: Details about the main background (`Object`). The `bg` object has the following properties:

| Property | Description |
| :------------- | :------------- |
| `width` | Width of the board background (`Number`) |
| `height` | Height of the board background (`Number`) |
| `src` | Source of the background image (URL, usually data URI) |

`otherbg`: Other image files (`Object`). These images are all known fixed height, so only their sources are specified.

| Property | Description |
| :------------ | :------------- |
| `boardselect` | Source of the board select image |
| `boardlogo` | Source of the board logo image |
| `largescene` | Source of the large scene background image |
| `conversation` | Source of the conversation background image |
| `splashscreen` | Source of the splashscreen background image |

`spaces`: Array of space information. The array entries are objects with the following properties.

| Property | Description |
| :------------- | :------------- |
| `x` | X offset of the space, from the upper left corner of the board (`Number`) |
| `y` | Y offset of the space, from the upper left corner of the board (`Number`) |
| `type` | Space type (see Unified Space Type enum below) |
| `rotation` | Rotation of arrow space, only present for user-customized arrow spaces |

`links`: Mapping of space index to one or more space indices (`Object`). This forms the connections on the board. Values may be an array of space indices or just a space index.

`}`

### Unified Space Type enum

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
| `0xA`  | Item space |
| `0xB`  | Battle space |
| `0xC`  | Bank space |
| `0xD`  | Arrow space |
| `0xE`  | Black Star space |
| `0xF`  | Game Guy space |
