Support for **custom events** has been incorporated into PartyPlanner64. Unlike other features of the editor, custom events require knowledge of MIPS assembly in order to create. However, once a custom event is made, it can be shared with others, and will be embedded into the board JSON files for distribution.

> Custom event support is currently an "advanced" feature, hidden behind a switch in the Settings page.

## Creating custom events

The top toolbar displays an Events button. This will take you to the Event List view, where you can see the current events that you have created or imported.

From the top toolbar in the Event List:
* The Create Event button will take you to the Event Editor.
* The Import Event button will prompt you to open an assembly `.s` file.

In the listing of events:
* The trash can icon will delete an event from PartyPlanner64.
* The download icon will export the event as an assembly `.s` file.
* Clicking on the event text will bring you to the event assembly editor to edit the chosen event.

### Event Editor

When you open the Event Editor, you are presented with a programming text area and a few other controls. This text area is enhanced to give you MIPS syntax highlighting and supports autocomplete.

An "event" is a function that will execute when the player passes or lands on a space. So for your convenience, the text area is pre-populated with an example call stack setup. (The game will `JAL` your event code starting at the top.)

When you attempt to save your event, it will be test assembled to verify that it is valid. The editor will also test assemble custom events prior to allowing users to overwrite boards with them.

### Event file format

For PartyPlanner64 to understand an event file, it must have a comment header with the following fields. The controls beside the programming text area help configure these fields automatically if you fill them in.

    ; NAME: My Event
    ; GAMES: MP1_USA,MP2_USA,MP3_USA
    ; EXECUTION: Direct

| Field | Description |
|-------|-------------|
| `NAME` | A descriptive name for your event. This will appear when users go to select an event for a space. |
| `GAMES` | A comma-delimited list of game titles that the event is compatible with. |
| `EXECUTION` | Controls how the event is executed by the engine. For simpler events, `Direct` is usually the right option. Using `Process` will only be useful for very advanced programmers, as it requires advanced game engine knowledge. |

### Editor features

#### Symbols

Symbols defined in the [symbols repository](https://github.com/PartyPlanner64/symbols) will be made available to you automatically. These are existing functions that are in game memory, ready for you to use. If you discover new symbols, please contribute them to the symbols repository so they can be made available to all custom events!

#### Autocomplete

* If you type `JAL` followed by a space, and press Ctrl+Space, you'll be presented with the function symbols that are available based on the Supported Games you've chosen for your event.
* In other contexts, Ctrl+Space will show all symbols (functions as well as memory addresses with known values).
* Pressing `.` (dot) followed by Ctrl+Space will show you the available assembler directives.
