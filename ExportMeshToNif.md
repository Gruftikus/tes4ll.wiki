Exports the mesh of the `-map` to a NIF file.

The syntax is identical to [`ExportMeshToObj`](https://github.com/Gruftikus/lltool/wiki/ExportMeshToObj), but with the following additional features.

## Options

### Boolean

* `-useshapes`: Uses shapes and not strips (faster in generation).
* `-makeninode`: Makes a new NiNode (see below)

## Multiple meshes support

The commands is able to store multiple meshes in one file. To do so, the first command must use the option `-makeninode`. All meshes (NiTriStrips and NiTriShapes) are attached to this NiNode. The last command must use `-filename`. This stores all collected meshes, and cleans the NiNode.