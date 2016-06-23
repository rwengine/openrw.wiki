# Install dependencies 

## Linux
### Ubuntu
```
sudo apt install libbullet-dev libsfml-dev libmad0-dev libglm-dev libsndfile-dev libopenal*
```


## Mac OS
Mac users should install Xcode and those packages from Homebrew:
```
brew install cmake bullet glm libsndfile mad openal-soft sdl2
```

OpenAL requires linking:
```
brew link --force openal-soft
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
* BUILD_TESTS — Build the test suite
* BUILD_VIEWER — Build the Qt GUI for viewing data
* BUILD_SCRIPT_TOOL — Build the script disassembler
