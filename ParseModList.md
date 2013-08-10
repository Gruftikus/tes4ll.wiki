## Options

Reads the mod list, either given by the command line, the batch variable $_modlist or, if nothing is given, the list is filled by the standard plugin collection (Plugins.txt)

The game installation path is read from the Win-Registry and written to the variable `$_gamedir`.

### Boolean

* `-cd`: changes the working directory the the data directory (i.e. where the esp/esm files are located)