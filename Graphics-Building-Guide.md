## Overview
Graphics codes use two building tools:
- [Conan](https://conan.io/center/), which is a package manager to install libraries.
- [CMake](https://cmake.org/), which is a build generator that can generate build files depending on the system.

The general steps are
```bash
mkdir build
cd build
conan install .. -s build_type=Release --build missing
cmake ..
```

For those unfamiliar with CMake, it does not build the project, but generates a profile to build the project.  
On Windows, it will generate a Visual Studio solution by default.  
On Linux, it will generate a Makefile by default.

### Linux + Makefile

After above steps, you should have the Makefile lying in your build folder.  
Simply call `make` or `make Client` to build the project.  
You may also call `make clean` to clean everything.

To run the binary, you call it from the root folder. This is because it finds and compiles the shader at the start.


### Windows + Visual Studio

After above steps, you should get something like this in your build folder:
![Build Folder](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/BuildDir.png)
Click the `GRAPHICS.sln` and you will have the project open in Visual Studio.