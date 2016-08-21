This page aims to describe the approach and techniques PartyPlanner64 uses. You'll want to review the [[game engine overview|Engine-Overview]] to understand the decisions described on this page.

## Board Format

PartyPlanner64 works with a universal [[board file format|Board-Format]] created for the purposes of the editor. The intent is to extend this format to support Mario Party 1, 2, and 3 boards. The board format is unique to the editor and does not contain any proprietary code.

### Why use a new format?

There are a couple other options PP64 could have chosen:
* Export IPS patch or some sort of binary diff
* Just export a ROM

These end up being inflexible and limiting. A patch file couldn't be applied to the game in a different region, and exporting only to a ROM would mean custom boards couldn't be easily distributed legally.

Having a custom format makes a lot of sense.
* Boards can be distributed legally, as long as the user has the rights to distribute the assets used for the board.
* The format is plain text and likely smaller than any patch format.
* PP64 can work with a simple structure that works well with modern programming (JSON).
* If other Mario Party editors should appear, they could share a common file type.

### Board Format Design Decisions

#### Abstracting out chains

The board format does not encode the complex chain structures from the game engine. Instead, there is simply a listing of spaces (very similar to the board definition structure) and a separate map structure mapping space index to the possible path options.

The positives of this approach:
* It maps well to the mental model most people would probably have when imagining what the data structure would look like (without knowing about chains).
* I haven't come up with a way to express chains simply in UI, particularly the useful ability to reuse the same spaces with different chains. (A simple example to visualize this would be a running track; a track board could have one circle of spaces and separate chains for each "lap.")
* I haven't thought much about it, but I imagine it would be hard to maintain chains from code as the user is editing the board.

The drawback is simply that the complex separate-chain same-spaces implementation cannot be represented. This makes exporting the original boards (and writing them back again) impossible for now (among many other difficulties).

I would be open for any discussion about this. I have thought about implementing an advanced UI mode that opens up these possibilities, and extending the board format.

#### Abstracting out chain events

As the game engine overview describes, chain merges and chain splits are implemented as events. For the simple cases, it doesn't really make sense. This is one of the main critiques I would have for the engine (imperative code required for very common tasks).

In the board format, the mapping structure simply includes these connections because it doesn't care about chains. The editor bears the responsibility of generating the chains when writing to ROM. This reduces game engine knowledge needed to use the editor, and keeps the UI simple.

## HVQ

PP64 doesn't know anything about [[HVQ|HVQ-Image-Format]], which is surprising given how important it is!

For Mario Party 1, PP64 patches the HVQ decompression in ROM with a small ASM hook, and writes a couple dozen lines of logic to check whether the file being decoded is actually HVQ. If not, it performs a direct copy. If it sees HVQ, it jumps back to the original HVQ decode method. This lets PP64 write raw RGBA5551 images in place of HVQ files. This might save performance, but the real reason it is done is because nobody has figured out HVQ!

Mario Party 2 and 3 essentially implement the above workaround for PP64, because they store some images in compression type 3 (a simple run length encoding). So PP64 just relies on compression type 3 for all images it writes for these games.

It would be nice to support viewing the original board images. If you think you're up for it, check out the HVQ page and try to reverse the remainder of the HVQ algorithm!

## RAM

Storing uncompressed background image data will cause the game to totally break, because the game's temporary heap gets blown out by the larger-than-HVQ raw files, and it runs into the permanent heap. Of course the follow-up solution to this was to move the heaps!

The big drawback is that this requires real N64s to have an Expansion Pak to run modified ROMs. PP64 moves the main heap into the upper 4MB the Expansion Pak offers, and increases the size of the temporary heap.

## Other Editor Data Handling

### Filesystems

The main, HVQ, string, animation, and audio sections are initially completely extracted into simple JS arrays. This incurs an initial expense when loading a ROM, but makes individual file changes cheap.

When a board is overwritten, the necessary files are replaced in browser memory.

When the ROM is saved, the filesystems are recreated once and the ROM is updated to reference them at their new locations.

A previous implementation attempted to directly write file changes to ROM one by one, and understandably was very slow and prone to errors. The filesystem creation code ends up being quite simple, while direct file writes plus maintaining a valid ROM is quite difficult.

#### Compression

The main filesystem is mostly comprised of compressed files. PP64 currently does not compress any main filesystem data when overwriting it, mostly because the algorithm hasn't been bothered to be written. In practice, main filesystem changes are minor so this isn't as costly as the HVQ workaround.

I would gladly take a pull request with any of the compression implementations!
