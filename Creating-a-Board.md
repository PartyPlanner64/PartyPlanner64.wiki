Creating your own board requires little more than PartyPlanner64 and an image editor.

## Adding a new board

When PartyPlanner64 is opened, you will have a new board open for editing. Boards you have made appear in the **board list** on the left as cards.

## Creating the assets

Your new board will appear very blank at first.
* You can set the main background by clicking **Set BG** in the toolbar.
* All other assets and details are changed from **Edit Details** in the toolbar.

#### Main background

> Used during the main gameplay, and for the _Overview_ map.

The board itself should be a single `960 x 720` image.
* Try to model the style used by some of the [original boards](http://www.vgmaps.com/Atlas/N64/), and include a slight 3D effect. Incorporating direction arrows is also recommended.
* Do not include spaces in the image, because PartyPlanner64 is used to add these on top.

#### Large scene background

> Used at the start and end of the game with Koopa Troopa and all the players. Used behind the Mini-Game results screen.

This background should be a `320 x 240` (game resolution) image. The image should be a 3D scene with roughly half of the lower part of the image dedicated to standing room for the players.

#### Conversation background

> Used when talking to various characters (Bowser, Koopa Troopa, Boo, Toad, etc.)

This background should be a `320 x 240` (game resolution) image. The image should be a 3D scene with roughly half of the lower part of the image dedicated to standing room for the characters.
* It could be the same as the large scene background, but variety is nice.

#### Splashscreen background

> Used after choosing the game settings and the logo flashes on screen.

This background should be a `320 x 240` (game resolution) image. It is typically a large, impressive scene related to the board, but it could be anything really.

#### Board logo

> Appears over the splashscreen background.

This image should be `250 x 100`. It is currently shrunk a little bit depending on the replaced board. It should contain the title of the board. The original board logos all are styled related to the board theme.

#### Board select image

> Appears in the warp pipe when choosing a board

This image should be `128 x 64` and should be made with the consideration that it will be automatically rounded/masked at the corners. [This mask](http://i.imgur.com/sj729Rg.png) can be used to help select that area in an image editor. You also should switch the image to indexed color mode with at most 256 colors (usually a setting in an image editor).

The image will be automatically masked for you and will be checked against the color restrictions mentioned above. It will be reduced to 8-bit color by a naive algorithm if the color count is too high, so for the best quality, use an image editor to reduce the palette.

## Other details

#### Board name

The board name should be a single line describing the board. It shows up in various places, particularly when selecting a board.

#### Board description

Each of the original boards shows a description below the board name when choosing a board. The original descriptions all start with _"Use your Star Power to ..."_ but you can write whatever you want in these two lines.

#### Background music

This music is played while on the board itself and through conversations. Currently, you can only choose from the existing soundtrack of the game.

#### Difficulty

The original boards were ranked 1 - 3 stars to indicate level of difficulty. PartyPlanner64 exposes a 1 - 5 ranking that can be set based on how tough you think your board is.

## Editing the board

#### Spaces

When all the assets have been added to the board in PartyPlanner64, you should place the spaces.

The available space types are found in the **Toolbox** window starting with the simple blue space.

The different spaces behave as follows:
* **Blue**: Gives +3 coins normally.
* **Red**: Takes -3 coins normally.
* **Happening**: You will need to hook an event to this space, otherwise it does nothing.
* **Star**: Possible location Toad will appear to give a star.
* **Mini-Game**: Causes a single player Mini-Game to begin.
* **Chance**: Enters chance time (only if the Chance Time event is attached).
* **Mushroom**: Allows the player to role again, or poisons them next turn.
* **Bowser**: Sends the player to Bowser, who always has tricks up his sleeve.

The **Invisible** space is likely the only type that players may be unaware of, because it does not appear visually. It has a variety of purposes:
* Directs the player along a path between two distant spaces.
* Used at a branching point between two paths.
* Used to place characters like Bowser, Toad, Koopa Troopa, and Boo.
* In general, used as a space that doesn't count against steps remaining.

#### Characters

Certain characters can appear on the map along with the players, mostly as decoration in association with a certain event. These are found below the spaces in the **Toolbox**.
* With one of these selected, you can click anywhere on the map and the character will be placed with a new invisible space.
* If you instead click an existing space, the character will be added to that space.

> There are strict counts of how many characters can be added to a board. This can vary depending on the board you overwrite.

**Toad**: Include up to one Toad per star space, and preferably keep the Toad nearby to the space. Only the active star space's Toad will appear, and nearest Toad to the space will be considered associated with a particular star space.

**Bowser**: Include at most one Bowser, typically near a space with a `Bowser` event.

**Boo**: Include 1 - 2 Boos, typically near `Boo` events.

**Koopa Troopa**: Include at most one Koopa Troopa, typically near the start space and associated with a `Pass Start` event.

#### Board flow

With spaces in place, you now need to connect them. The top actions in the **Toolbox** can assist with this.
* **Move**: Lets you click and drag existing spaces on the board.
* **Line**: Create a line by clicking down on one space and releasing on another.
* **Sticky Line**: Similar to the line tool, but you can create a series of connections faster by dragging through multiple spaces at once.
* **Delete**: Erases a space from the board, and any of its connections.

> Branching is currently limited to **2** directions, or the board cannot be used to overwrite another. In the future, this restriction could be lifted.

## Overwriting a ROM board

Boards that meet certain criteria can replace the existing boards in the game.

First, load a compatible Mario Party ROM by clicking **Load ROM** from the toolbar.

> Currently, only the USA Mario Party ROM is supported. Previously edited ROMs from PartyPlanner64 are also compatible.

Then, select the board you want to write from the board list, and click the **Overwrite** dropdown that appeared in the toolbar. The available ROM boards to overwrite will be listed.

If your board is simple enough to be inserted into the ROM, you will be able to select one of the existing board to overwrite. If there are some issues preventing overwriting, they will be indicated below the board as warnings.

> Currently, you can only overwrite DK's Jungle Adventure.

> Even if you receive no warnings, there could be problems when running the game. File an Issue if you think there is a board validation rule that should be added, or something should be working when it is not.
