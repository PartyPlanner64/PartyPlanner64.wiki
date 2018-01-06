PartyPlanner64 includes a **Model Viewer** feature that allows you to view and export the 3D model data present in the N64 Mario Party titles.

## Model Export

Models are able to be exported in the [glTF file format](https://github.com/KhronosGroup/glTF) currently. The file presented to you is a ZIP archive containing the glTF model, data, and textures.

Unfortunately, due to several factors (glTF being a very new format, the Mario Party model data not being completely understood) the quality of the model exports is not very good.

### Blender

1. Unzip the file downloaded from PP64
2. Go to **File -> Import**
3. Select the `model.gltf` file for import

If you don't see an option for importing glTF, you aren't in the future yet and will need to install a Blender addon to add support for glTF import. I would recommend this one, and following the instructions to install it.
* https://github.com/ThaumRystra/gltf-blender-importer ([Instructions](https://github.com/ThaumRystra/gltf-blender-importer/blob/master/INSTALL.md))

### Sketchfab 

The [Sketchfab website](https://sketchfab.com) seems to have decent glTF rendering support. You'll need an account (free) but after that it is pretty simple to upload models to view them.

### BabylonJS

This is decent glTF viewer: http://sandbox.babylonjs.com/