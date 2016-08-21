There are many articles on this wiki that give a very technical look at certain file types or ROM structures. The intent of this page is to give a higher level overview of some aspects of the game engine during board play.

## Board logic

### Initialization

The game is really a collection of different _scenes_ that are transitioned too, one followed by the other. So the first thing that happens when the main board is visited is that a chunk of scene-specific machine code is copied into memory. This code contains hard-coded logic for the board on how to initialize it, draw all the characters around the map, pick the Toad star location, do different space events, etc.

This initialization is not well understood yet, but the important thing to keep in mind is that there is a large portion of _board-specific ASM_ that gets loaded into a contiguous RAM region. Scrolling through the code within that region tends to go from lowest level (board initialization) to higher level (space events).

### Background

Based on the board being played, the game chooses a background to load. The backgrounds in the game are static images that stylistically are made to appear somewhat 3D.

Since the board (`960 x 720` or `1152 x 864`) is much larger than the screen resolution (`320 x 240`), the entire board image is not (cannot?) be drawn or loaded into memory at once. Only the portion of the background that is visible is loaded.

This is accomplished by storing the background as tiles in the HVQ filesystem, where each background tile is an HVQ image of size `64 x 48`. If you move the camera around the board, tiles are dynamically loaded and removed from memory. The game only needs to render a `6 x 6` set of tiles to give the illusion of the entire board being panned over (the entire board is at least `15 x 15` tiles).

### Scenes

In Mario Party 1, there is an occasional soft transition to a scene where player(s) talk to certain characters, like Toad or Bowser. The same tiled background technique is used here, although the scenes have a fixed camera so the background is simply a set of `5 x 5` tiles that never move. The 3D characters are placed such that they appear to be standing within the 2D background.

There are still some scenes in the sequels, but they were mostly replaced with dialog boxes with the characters that just appear over the main board. This was probably done, at least in part, to save memory and avoid having to include all the scene backgrounds.

### Spaces

Spaces are not part of the background image; they are drawn on top. The space data is loaded from board definition files in the main filesystem, which contain the coordinates and type for each space.

A transformation is applied to the space coordinates to make them align with the background image. If you were to render the coordinates exactly as they are stored in the ROM, they would not align. They are stored as if the board was totally flat, whereas the board image usually has some illusion of perspective.

It seems strange to store the data like this. It may just be a side effect of the spaces being drawn in the "3D space."

The space data is loaded towards the top of the temporary heap.

### Connections

The players proceed through fixed paths around the board. Some of this path information is also stored in the board definition file (static) while an unfortunate amount of it is hardcoded in ASM (dynamic).

#### Static Connections

The board definition file includes a set of _chains_, which are small sequences of spaces. Typically a chain is made from a series of spaces that do not branch, and often do not have any other chains merging into them.

For example, this could be one way to split part of the board into chains.

# ![Chains Example](http://i.imgur.com/KrvAQ6L.png)

While a player is within a chain, they don't really need to make any branching path decisions and the game simply moves the player along the chain.

Chain data is also loaded into the temporary heap shortly after the space data.

#### Dynamic Connections

When a player reaches the end of a chain, the possible options are varied.

1. The player _merges_ into another chain.
2. The player has a _branching_ decision to make, and based on the decision will be sent to one of two options.
3. Some other crazy event happens (warp, cloud picks you up, etc.)

In implementation, these are all _events_, which are described in more general fashion in the next section.

### Events

#### What Are They?

An event, for our purposes, is a hard coded function pointer call that fits within a certain common pattern the game uses.

Events can fire in the following situations:

1. A player touches a space (walking past it).
2. A player lands on a space.
3. A turn begins (unusual)

What are some examples of each?

1. Walking over the star space triggers event code to visit Toad.
2. Stepping on a happening space triggers some surprise event.
3. Bowser's Magma Mountain uses an event to countdown volcano eruption cooldown at the start of a turn.

#### Event Structures

##### Space Event Table

At the very end of the board's scene ASM, there is a space event table. This is a series of mappings between space indices and pointers to their event lists.

There can actually be multiple space event tables, which can be used to filter active events. For example, if you buy the option to turn off Boo, the game can simply ignore the Boo events which are placed in their own small space event table.

The details from this table seem to be merged into the space information that was copied into the temporary heap, so changing it mid-game may not take effect.

##### Event List

Event lists exist for the sole reason that there may be a (short) sequence of multiple events that could fire on a given space. An event list includes entries that specify:

1. When does the event fire? Walking over the space or landing on it?
2. A function pointer to the event ASM.
3. Sometimes "arguments" for the function are also present.

In practice there is usually only one event per space. A common situation for two events would be that the space has some typical event but is also at the end of a chain, so it would do a "chain merge" event to logically move the player to a different chain, then do the main event.

##### Event Functions

The event functions range from being common and generic to very board-specific complex events.

Some common simple events are the following.
* Send the player to a different chain.
* Prompt the player for a direction, then send them to the chosen chain.
* Visit Boo
* Visit Bowser
* Pass start

The ASM is very cookie-cutter for these, and they tend to be mostly identical between boards. They often are isolated functions that do not point to anything else, or maybe have a helper or two placed adjacent.

Some of the more complex events are below.
* Visit Toad for a star
* Happening space events
* In the sequels, banks and item shops are quite complex

You wouldn't think Toad's event would be complex, but it ties in to all the logic to switch where the next star is, which can vary greatly between boards. Addressing these kinds of board-specific events is one of the biggest challenges in making a generic board format for PartyPlanner64 and supporting overwriting multiple original boards.
