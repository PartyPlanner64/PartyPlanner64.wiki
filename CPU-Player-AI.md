This page documents some findings on the **artificial intelligence** of the CPU players.

## Board Play Decisions

> The notes here have only been confirmed against Mario Party 1.

The CPU players use a hard coded decision tree at each board junction to decide the direction they will take. The design of the board, as well as the current state of the game, are taken into consideration. When a leaf node of the decision tree is reached, probabilities present in that node are combined with RNG to decide whether the AI "obeys" the decision or not.

The AI handling code is slightly different for each game.

| Game              | RAM Address  |
| ----------------- |:-------------|
| Mario Party 1 (U) | `8003E9B0`   |
| Mario Party 2 (U) | `80044800`   |
| Mario Party 3 (U) | `800DA190` (Note: this is in an overlay, only present when applicable) | 

### AI Data Structures

A decision tree "grouper" node is passed to the AI data parsing routine. The grouper contains a list of decision nodes.

    struct DecisionTreeGrouper {
        DecisionTreeNode nodes[];
    }

A node can be one of several types, and is either a leaf or non-leaf node. Non-leaf nodes lead to another grouper.

    struct DecisionTreeNonLeafNode {
        u32 type;
        u32 node_data;
        u32 next_grouper_ptr;
    }

    // Mario Party 1, 2
    struct DecisionTreeLeafNode {
        u32 type;
        u32 node_data; // Varies based on type.
        u16 decision;  // Only 0 or 1
        u8 normal_hard_probability; // Percent likelihood of Normal/Hard CPUs taking the decision.
        u8 easy_probability;        // Percent likelihood of Easy CPUs taking the decision.
    }

    // Mario Party 3
    struct DecisionTreeLeafNode {
        u32 type;
        u32 node_data; // Varies based on type.
        // There is a decision and 4 probabilities packed into the remaining 32 bits.
        // Decision, Super Hard, Hard, Normal, Easy
        DDDD SSSS SSSH HHHH HHNN NNNN NEEE EEEE
    }


The node type determines what the `node_data` is, how it gets interpreted, and consequently, whether a non-leaf node is followed, or a leaf node decision is taken.

| Type   | `node_data`  | Description |
| ------ |:-------------|:------------|
| 0      | All zeroes   | Always the last node in a grouper. Can be leaf or non-leaf. |
| 1      | `u32` coin count | Node is accepted if player has the amount of coins. |
| 2      | Star bit flags | Node is accepted if current star matches one of the flagged bits.  |
| 3      | Remaining spaces bit flags | Node is accepted if `node_data & (1 << remaining_spaces)` is non-zero. |
| 4      | `00HJXXXX` | Perform one of the many (`J`) comparisons using `XXXX` and a specific halfword `H` from the global board state memory (starting at `0x800ED154` in MP1).<br />* `J == 0`: Accept node if `(u16[])0x800ED154[H] == XXXX`<br />* `J == 1`: Accept node if `(u16[])0x800ED154[H] != XXXX`<br />* `J == 2`: Accept node if `(u16[])0x800ED154[H] < XXXX`<br />* `J == 3`: Accept node if `(u16[])0x800ED154[H] <= XXXX`<br />* `J == 4`: Accept node if `(u16[])0x800ED154[H] > XXXX`<br />* `J == 5`: Accept node if `(u16[])0x800ED154[H] >= XXXX`<br />
| 5      | Three bit flags? | Node is accepted based on a heuristic that determines how many players are "beating" the current player. The heuristic appears to be derived from coin and star totals (?). For example, `001` would match if the player is being beaten by one other, `110` matches if the player is beaten by 2 players or all 3 other players. |
| 6      | Function pointer | Runs a custom function to decide. Basically a hook for custom AI logic. Function should return a true bit if the check passes. |
| 7      | Number turns elapsed | Node is accepted if the number of turns elapsed is at least equal to the value in `node_data`. |
| 8      | Item type | Node is accepted if the player has the specified item. Item type 1 (skeleton key) is commonly checked. (Confirmed for MP3 only.) |
| 9      | Number of spaces | Node is accepted if the player's actual space count remaining is at least the "number of spaces" the node indicates. (Confirmed for MP3 only.) |
| 10 (`0xA`) | `00CCSSEE` | Node is accepted if the player's current chain and space index is within the bounds provided. The player must be on chain index `0xCC` and `0xSS <=` their current chain space index `<= 0xEE`. (Confirmed for MP3 only.) |
| 11 (`0xB`) | `00CCSSEE` | Seems similar to type 10, except checks if any _other_ player falls into the given range. However, the logic (`800DA4B0` MP3 USA) doesn't appear to ever accept a node? |
| 12 (`0xC`) | `u32` coin count | Node is accepted if player does _not_ have the amount of counts. (Confirmed for MP3 only.) |
| 13 (`0xD`) | `u32` player | Node is accepted if player is the one specified. (Is the player Mario (0)? Luigi (1)? etc. Confirmed for MP3 only.) |
| 14 (`0xE`) | `PPCCSSEE` | Node is accepted if player `0xPP`'s current chain and space index is within the bounds provided. The player must be on chain index `0xCC` and `0xSS <=` their current chain space index `<= 0xEE`. (Confirmed for MP3 only.) |
| 15 (`0xF`) | `00CCSSEE` | Node is accepted if the player index at `0x80102BC2`'s current chain and space index is within the bounds provided. The player must be on chain index `0xCC` and `0xSS <=` their current chain space index `<= 0xEE`. (Confirmed for MP3 only.) |
| 16 (`0x10`) | `u32` coin count | Tests if any other player has a certain amount of coins. Like type 11, I don't see where it actually accepts a node based on this test. (Confirmed for MP3 only.) |