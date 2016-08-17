# Pre-steps

You usually have to install dependencies or set up your toolchain before you can start building OpenRW.

## Linux

*It is assumed that you have a toolchain installed (including `git`, `gcc`, `cmake` and all standard libraries)*

### Ubuntu
```
sudo apt install libbullet-dev libsdl2-dev libmad0-dev libglm-dev libsndfile-dev
```

### Arch Linux
```
pacman -S bullet glm libmad libsndfile sdl2
```
*Note that there is an [AUR package](https://aur.archlinux.org/packages/openrw-git/) which is maintained by a community member.*

## Windows

### MinGW / MSYS

Start a MSYS shell and install the MinGW packages using the following command

```
pacman -S mingw-w64-x86_64-toolchain
```

*Note that this installs the 64-Bit toolchain. If you want to produce 32-Bit code you should instead install packages starting with `mingw-w64-i686-` instead of `mingw-w64-x86_64-`*

*FIXME: This is still missing a number of packages*

### Microsoft Visual Studio 2015

*For Windows the build is a lot more complicated. It is recommended that you use the MinGW / MSYS toolchain on Windows instead.*

* Install CMake
  * You can [download any Windows version here](https://cmake.org/download/)
* Install Boost
  * You can either build it from source or, the recommended way, install it from binary: [32 Bit version](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/boost_1_61_0-msvc-14.0-32.exe/download) or [64 Bit Version](https://sourceforge.net/projects/boost/files/boost-binaries/1.61.0/boost_1_61_0-msvc-14.0-64.exe/download)
* Download our OpenRW dependencies package (includes binaries for Bullet, OpenAL, SDL2, GLM)
  * Available as [32 Bit version] or [64 Bit version] *FIXME: Not available yet*
* Install some git client such as [Git for Windows](https://git-scm.com/download/win)

## macOS
Mac users should install Xcode and those packages from Homebrew:
```
brew install cmake bullet glm libsndfile mad sdl2
```

## OpenBSD
Only tested on -current
```
pkg_add cmake libmad libsndfile glm bullet sdl2 gcc-4.9
```

On OpenBSD you will also need to tell openrw to build using `egcc` and `eg++`:
```
export CC=egcc CXX=eg++ 
```

# Getting the source code

```
git clone --recursive https://github.com/rwengine/openrw.git openrw
```

*Alternatively you can [download the latest source code package](https://github.com/rwengine/openrw/archive/master.zip)*

*Note that you must use the recursive option to also clone the submodules.*

# Build

## Most platforms

```
mkdir openrw-build
cd openrw-build
cmake -DCMAKE_BUILD_TYPE=Release ../openrw
make
```

## Windows

### MinGW / MSYS

```
mkdir openrw-build
cd openrw-build
cmake -DCMAKE_BUILD_TYPE=Release ../openrw -G"MSYS Makefiles"
make
```

### Microsoft Visual Studio 2015

#### Using the console (recommended)

*FIXME*

#### Using the GUI

*FIXME*

# Additional CMake Build options

The default build configuration will only build rwgame. To build other components:
* `BUILD_TESTS` — Build the test suite
* `BUILD_VIEWER` — Build the Qt GUI for viewing data
