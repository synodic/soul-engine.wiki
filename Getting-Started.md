## Setting Up Your Development Environment

To start development on Soul Engine, you first need to set up the environment you want to develop with.  While we have a CMake project defined, it is currently only tested with the Visual Studio 2017 compiler and all other environments are untested. 

CUDA has specific compilers that it is compatible with. Make sure this dependency is met when choosing yours.

### Manual Dependencies
In order to use Soul Engine you will have to download and install some dependencies.  Most of these dependencies will be automatically managed when you configure the CMake project. The following need to be manually installed.

* [CMake 3.12.2](https://cmake.org/download/) This is the build generator that Soul Engine utilizes. Version 3.11.2 and above is required to support Boost 1.66.
* [Vulkan SDK 1.1.82.1](https://vulkan.lunarg.com/sdk/home) To satisfy this dependency, a single download is needed as the SDK declares a system environment variable. Other platforms outside of Windows have not been tested.
* [CUDA 10 (not yet available)](https://developer.nvidia.com/cuda-downloads) You do not need a NVIDIA GPU to compile a CUDA program. Similar to Vulkan, a system definition is created, so no more work needs to be done outside the download. However, you do not need to have this present if you will not be developing or using CUDA related modules.

### Other Dependencies
These dependencies are satisfied automatically via Hunter, the current package manager as of 9/9/2018.

* [GLFW](https://github.com/glfw/glfw)
* [GLM](https://github.com/g-truc/glm)
* [stb_image.h](https://github.com/nothings/stb)
* [GTest](https://github.com/google/googletest)
* [Flatbuffers](https://github.com/google/flatbuffers)
* [Boost 1.66](http://www.boost.org/users/history/version_1_66_0.html)

#### General Installation - Windows
1. Fork (make a copy) both the Soul Engine and Soul Editor Repositories 
2. Clone the forked Soul Engine and Soul Editor repository to your computer.
   - ****Ensure the names of the directory are exactly "Soul Engine" and "Soul Editor".**
   - For more information on Forking and Cloning Repositories:
     - [Cloning a repository](https://help.github.com/articles/cloning-a-repository/)
     - [Fork a repo](https://help.github.com/articles/fork-a-repo/)
3. Install all manual dependencies.
   - [CMake 3.12.2](https://cmake.org/download/)
   - [Vulkan SDK 1.1.82.1](https://vulkan.lunarg.com/sdk/home)
   - [CUDA 10](https://developer.nvidia.com/cuda-downloads)
4. Restart your computer
5. Configure the CMake project. For example, you can open the CMake GUI and point it to the directory to build. The default build location is `.../Soul Engine/Build`.
   1. Set the source code to C:/.../Soul-Engine.
   2. Set Build location to  C:/.../Soul-Engine/Build (Manual add the "Build")
   3. Then click generate.  

      ![](https://i.imgur.com/lzUp29W.png)

      Possible Errors:

      ![Vulkan Error](https://i.imgur.com/MWZB1Zj.png)

      If this error occurs go to control panel->System then click advance system settings. A new window should appear and 
      in the "Advance Tab click "Environment Variables" and look for "VULKAN_SDK" under "System Variables.  

      ![Error Correction GIF](https://i.imgur.com/NhLFhKT.gif)

      If "VULKAN_SDK" is not under "System Variables re-install Vulkan and restart your computer. 
      Then try again to generate the project.
  
6. Repeat for `Soul Editor`.
7. Build the Soul Engine library
8. Build the Editor executable

#### General Installation - OSX

**TODO** - Contributions Welcome

#### General Installation - Linux

**TODO** - Contributions Welcome

#### Running an Application

**TODO** - Contributions Welcome


