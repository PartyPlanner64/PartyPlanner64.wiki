The following are some instructions and tips on how to debug PP64 or the games themselves.

### Enable "Debug features" in PP64

Go to **Settings -> Debug features** to enable various debugging features of PP64.

#### Space Index Overlays

The space indices for each space will be overlaid in the board renderer. This is helpful when trying to debug the running game, as the space indices are how the game refers to each space.

#### Debug output

The browser console will fill with anything that has been `$$log`ged when the debug features are enabled. This can help with debugging what PP64 is doing.

#### Debug view

The header toolbar will contain a "Debug" option, which opens a view that provides several debug features.

##### File System Import/Export

These will let you download and upload a zip of decompressed files from the game's filesystem.

A typical way to use this is:
* Extract the entire file dump.
* Modify some of the files.
* Zip the files back up.
* Import the zip, and the files will be replaced in working memory and will be applied to the game when you press **Save ROM**.

Preferably, only include the files/folders that you have modified when you create a new zip file, because the import will take every file you give it and overwrite the in-memory copies. That would undo a board overwrite if you did the import after the overwrite, for example.

##### Export images

This will go through the loaded ROM and attempt to extract every image PP64 can find. A zip file will then be downloaded with the images in PNG.

The images come from the main filesystem, so the folders/file numbers correspond to the main filesystem indices.

##### Address conversion

ROM to RAM address conversion is available here. The conversion considers memory overlays when relevant.

##### Overlay options

- Overlay binaries can be downloaded.
- An overlay can be replaced with a copy you upload.
- Overlay details can be printed to the console.