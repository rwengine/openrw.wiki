# Building OpenRW
There are currently no official builds of OpenRW available, we recommend building from source. See [Building](https://github.com/rwengine/openrw/wiki/Building) for instructions on how to do this for your operating system. However, Some users have already packaged OpenRW for certain operating systems.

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

# Help & support
If you need help running openrw please check the subreddit [r/openrw](https://reddit.com/r/openrw) or the IRC channel #openrw on chat.freenode.net. Do not post support issues on GitHub as they will be closed.

# Reporting issues
If you would like to report an issue with OpenRW, please check the [issues](https://github.com/rwengine/openrw/issues) page first to make sure it has not already been reported. You may be able to provide extra information on an already reported issues.

# Contributing
If you would like to contribute features or fixes to OpenRW, please read the [Contributing](Contributing) and [Development](Development) pages for more information.
