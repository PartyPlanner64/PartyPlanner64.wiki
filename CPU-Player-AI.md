This page documents some findings on the **artificial intelligence** of the CPU players.

## Board Play Decisions

> The notes here have only been confirmed against Mario Party 1.

The CPU players use a hard coded decision tree at each board junction to decide the direction they will take. The design of the board, as well as the current state of the game, are taken into consideration. When a leaf node of the decision tree is reached, probabilities present in that node are combined with RNG to decide whether the AI "obeys" the decision or not.

### AI Data Structures

> The AI data parsing routine is at `8003E9B0` in Mario Party 1.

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

    struct DecisionTreeLeafNode {
        u32 type;
        u32 node_data; // Varies based on type.
        u16 decision;  // Only 0 or 1
        u8 normal_hard_probability; // Percent likelihood of Normal/Hard CPUs taking the decision.
        u8 easy_probability;        // Percent likelihood of Easy CPUs taking the decision.
    }

The node type determines what the `node_data` is, how it gets interpreted, and consequently, whether a non-leaf node is followed, or a leaf node decision is taken.

| Type   | `node_data`  | Description |
| ------ |:-------------|:------------|
| 0      | All zeroes   | Always the last node in a grouper. Can be leaf or non-leaf. |
| 1      | `u32` coin count | Node is accepted if player has the amount of coins. |
| 2      |  |  |
| 3      |  |  |
| 4      |  |  |
| 5      |  |  |
| 6      |  |  |
| 7      |  |  |