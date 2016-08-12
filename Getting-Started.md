# Building OpenRW
See [Building](https://github.com/rwengine/openrw/wiki/Building)

# Running

## rwgame

This is the game binary. Before running the game a config file is needed, by default
the game will look for ``~/.config/OpenRW/openrw.ini``, which should look like:

```
[game]
path=/opt/games/Grand Theft Auto 3/        ; Game data path
language=american                          ; Game language

[input]
invert_y=0                                 ; Invert camera Y
```
Eventually the game will write this for you, but currently it must be done by
hand.

The `path` must point to the directory where "gta3.exe" is located. This must be an existing installation of the game. See [this guide to find out how to extract the necessary data from your game discs](https://github.com/rwengine/openrw/wiki/Preparing-the-game-data) if you don't have an existing installation.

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
