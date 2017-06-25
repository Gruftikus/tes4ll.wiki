Creates a BSMultiBoundNode NIF object, and attaches the mesh as a child.

## Options

### Boolean

* `-writeonly`: Closes the file, and removes the BSMultiBoundNode root object
* `-makelocalbsnode`: Makes a new BSMultiBoundNode (as a child of root)
* `-makebound`: Adds a BSMultiBound and BSMultiBoundAABB

### Values

* `-loc_transx`, `-loc_transy`, `-loc_transz`: makes a local transformation, and sets the translation vector in the NIF structure

## Global variables

* `_nif_version`: the NIF version