# Pre-steps

You usually have to install dependencies or set up your toolchain before you can start building OpenRW.

## Linux
### Ubuntu
```
sudo apt install libbullet-dev libsdl2-dev libmad0-dev libglm-dev libsndfile-dev libopenal*
```

### Arch Linux
```
pacman -S bullet glm libmad openal libsndfile sdl2
```
Note that there is an [AUR package](https://aur.archlinux.org/packages/openrw-git/) which is maintained by a community member.

## macOS
Mac users should install Xcode and those packages from Homebrew:
```
brew install cmake bullet glm libsndfile mad openal-soft sdl2
```

OpenAL requires linking:
```
brew link --force openal-soft
```

## OpenBSD
Only tested on -current
```
pkg_add cmake libmad libsndfile openal glm bullet sdl2 gcc-4.9
```

On OpenBSD you will also need to tell openrw to build using `egcc` and `eg++`:
```
export CC=egcc CXX=eg++ 
```

# Build

Check out the repository, using git:
```
git clone --recursive https://github.com/rwengine/openrw.git openrw
mkdir openrw-build
cd openrw-build
cmake -DCMAKE_BUILD_TYPE=Release ../openrw
make
```

## Build options
The default build configuration will only build rwgame. To build other components:
* `BUILD_TESTS` — Build the test suite
* `BUILD_VIEWER` — Build the Qt GUI for viewing data
* `BUILD_SCRIPT_TOOL` — Build the script disassembler
