### Build Instructions Coming Soon ###

UFO-Cells does under the hood use a graphics toolkit called PixelGameEngine. PixelGameEngine depends on OpenGL. On Windows those dependencies are already installed by the drivers, but on Linux there are a few additional things you need to install.
```
install libopengl-dev
install libglx-dev
install libpng-dev
install libx11-dev
install libthread-pool-dev?
Do you need libopenal-dev?
```

A typical UFO-Cells project ought to look like this.\n

```
root
 |_/build
 |_/external/UFO-Cells
 |_/res
 |_/src
 |_CMakeLists.txt
```

Thus you need to create a folder called "build", "external", "res", "external" and then a "CMakeLists.txt" file.
1. Open /root in terminal.

2.
```
cd external.
```
3.
```
git clone https://github.com/UbuntuJackson/UFO-Cells.git
```
4.
```
cd build
cmake .. -DCMAKE_CXX_FLAGS="-ggdb"
make
```