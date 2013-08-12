Creates a map and fills the content using the `$_modlist` (the esp/esm files).

## Options

### Boolean

* `-center`: centers the reduced map (if `-dimX` or `-dimY` is used)

### Values

* `-name` [optional, default=`_heightmap`]: the name of the height map.
* `-water` [optional, default=`_watermap`]: the name of the map of the water plane.
* `-dimX`, `-dimY` [optional]: reduces the map to x*y cells.

### Comments.

Oblivion uses a cell grid. Each of the cells covers 4096x4096 game units and 32x32 height points. Moreover, 32x32 cells define a "quad".

An overview about the game units and the heightmap can be found [here](http://cs.elderscrolls.com/constwiki/index.php/Oblivion_Units)

The water height in Oblivion is defined per cell. As one cell can contain only one water height, the water map is reduced such, that one pixel corresponds to one cell. 

