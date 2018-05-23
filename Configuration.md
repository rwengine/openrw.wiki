# Configuration folder

By default the game will look for the configuration file in the following directory:

* **Linux and BSD**: ``~/.config/OpenRW/openrw.ini``
* **macOS**: ``~/Library/Preferences/OpenRW/openrw.ini``
* **Windows and anything else**: `openrw.ini` in the current directory (usually where the rwgame executable is)

# Configuration contents

The contents of the file should look like:

```
[game]
; Game data path
path=/opt/games/Grand Theft Auto 3/
; Game language
language=american

[input]
; Invert mouse-look camera Y
invert_y=0

[window]
; Size of the window
width=800
height=600
; Start in fullscreen
fullscreen=0
```

(Eventually the game will write this for you, but currently it must be done by hand)

# Details

## `game`

* `path`: The path must point to the directory where "gta3.exe" is located. This must be an existing installation of the game. See [this guide to find out how to extract the necessary data from your game discs](https://github.com/rwengine/openrw/wiki/Preparing-the-game-data) if you don't have an existing installation.

* `language`: Typically available languages are: `american`, `french`, `german`, `italian` and `spanish`.
The language file must exist in your games `text` folder. You must specify the name without the `.gxt` suffix.

## `input`

* `invert_y`: Setting this to any other value than zero will invert the vertical mouse axis.