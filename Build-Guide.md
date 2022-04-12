## Overview

- Package Manager: [Conan](https://conan.io/)
- Build System: [CMake](https://cmake.org/)

```bash
mkdir build
cd build
conan install .. -s build_type=Release --build missing
cmake ..
```

## Visual Studio Setup

- Inside build directory, there would be `cse125-sp22-group4.sln`.
    ![Build Dir](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/newBuildDir.png)

- Inside visual studio, right click on the solution to set startup projects.  
    ![Startup Projects](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/newStartup1.png)

- Select `Server` and `Client` as startup projects, and place `Server` before `Client`.  
    ![Startup Projects](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/newStartup2.png)

- Go to Properties of target `Client`, go to Debugging, change working directory to `$(ProjectDir)/../..`
    ![Working Dir](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/newWorkingDir1.png)
    ![Working Dir](https://cdn.jsdelivr.net/gh/TonyZYT2000/ImageHost@master/newWorkingDir2.png)

- On the top menu, change compile option to `Release` and `x64`.