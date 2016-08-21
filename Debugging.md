The following are some instructions and tips on how to debug PP64 or the games themselves.

### Enable "Debug features" in PP64

Go to **Settings -> Debug features** to enable various debugging features of PP64.

#### Space Index Overlays

The space indices for each space will be overlaid in the board renderer. This is helpful when trying to debug the running game, as the space indices are how the game refers to each space.

#### File System Import/Export

You will see two new toolbar options, **Import file dump** and **Export file dump**. These will let you download and upload a zip of decompressed files from the game's filesystem.

A typical way to use this is:
* Extract the entire file dump.
* Modify some of the files.
* Zip the files back up.
* Import the zip, and the files will be replaced in working memory and will be applied to the game when you press **Save ROM**.

Preferably, only include the files/folders that you have modified when you create a new zip file, because the import will take every file you give it and overwrite the in-memory copies. That would undo a board overwrite if you did the import after the overwrite, for example.

#### Debug output

The browser console will fill with anything that has been `$$log`ged when the debug features are enabled. This can help with debugging what PP64 is doing.

### Export images

There is no UI for this, but just go to the browser console and execute the following:

`PP64.utils.dump.images();`

This will go through the loaded ROM and attempt to extract every image PP64 can find. A zip file will then be downloaded with the images in PNG.

The images come from the main filesystem, so the folders/file numbers correspond to the main filesystem indices.
