# Building OpenRW
See [Building](https://github.com/rwengine/openrw/wiki/Building)

# Running

## rwgame

This is the game binary. Before running the game a config file is needed, see [Configuration](https://github.com/rwengine/openrw/wiki/Configuration)

* Options:
    * -w **n**, -h **n** sets initial window size
    * --newgame starts a new game automatically
* Controls:
    * <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd>: Move
    * <kbd>Shift</kbd>: Sprint
    * <kbd>Space</kbd>: Jump
    * <kbd>F</kbd>: Enter/Exit Vehicle
    * Mouse Wheel: Cycle weapons
    * Mouse 1: Fire Weapon
    * *For more debug controls see [Development](https://github.com/rwengine/openrw/wiki/Development#developer-menu)*

## rwviewer

This is a Qt tool for opening the game data. It currently supports  looking at
objects and their models, and a primitive world viewer. It needs more work to
be useful for looking inside archives and viewing textures.

# Editing OpenRW
If you would like to contribute features or fixes to OpenRW, please read the [Contributing](Contributing) and [Development](Development) pages for more information.
