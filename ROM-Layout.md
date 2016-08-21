The first three Mario Party games for the N64 share a similar ROM structure. Like most ROM images, the structure is composed of a handful of contiguous substructures.

In order from beginning to end, the ROM is divided into the following sections:

* ASM / Code
* Main FS
* Strings
* HVQ FS
* Audio

PartyPlanner64 interacts with all of these sections when replacing a board to varying degree. While the code is currently a fixed size, the data sections may grow or shrink depending on the board replacement; PartyPlanner64 rewrites these sections when saving the ROM and updates the code to point to their new locations.
