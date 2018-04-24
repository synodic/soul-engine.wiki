## Setting Up Your Development Environment

To start development on Soul Engine, you first need to set up the environment you want to develop with.  While we have a CMake project defined, it is currently only tested with the Visual Studio 2015 compiler and all other environments are untested. 

CUDA has specific compilers that it is compatible with. Make sure this dependency is met when choosing yours.

### Manual Dependencies
In order to use Soul Engine you will have to download and install some dependencies.  Most of these dependencies will be automatically managed when you configure the CMake project. The following need to be manually installed.

* [CMake 3.11.0](https://cmake.org/download/) This is the build generator that Soul Engine utilizes. Version 1.11.0 is required to support Boost 1.66.
* [Boost 1.66](http://www.boost.org/users/history/version_1_66_0.html) The boost libraries need to compiled for your system prior to configuring the CMake project. A simple way to complete this is by downloading the [binaries](https://sourceforge.net/projects/boost/files/boost-binaries/) for your compiler. Without modifying the CMakeLists.txt file, the Boost package needs to be placed under `.../Soul Engine/Libraries/boost`
* [Vulkan SDK 1.1.70.0](https://vulkan.lunarg.com/sdk/home) To satisfy this dependency, a single download is needed as the SDK declares a system environment variable. Other platforms outside of Windows have not been tested.
* [CUDA 9.1](https://developer.nvidia.com/cuda-downloads) You do not need a NVIDIA GPU to compile a CUDA program. Similar to Vulkan, a system definition is created, so no more work needs to be done.

### Submodule Dependencies
These dependencies are satisfied automatically.

* [GLFW](https://github.com/glfw/glfw)
* [GLM](https://github.com/g-truc/glm)
* [stb_image.h](https://github.com/nothings/stb)
* [tinyobjloader](https://github.com/syoyo/tinyobjloader)
* [Boost DI](https://github.com/boost-experimental/di)
* [GTest](https://github.com/google/googletest)
* [Flatbuffers](https://github.com/google/flatbuffers)
* [Units](https://github.com/nholthaus/units)

#### General Installation - Windows
1. Clone the Soul Engine repository to your computer.
2. Install all dependancies
3. Configure the CMake project. For example, you can open the CMake GUI and point it to the directory to build. The default build location is `.../Soul Engine/Build`. If compiling with the Visual Studio 2017 generator, the `v140` flag will need to be used.
4. Build as usual

#### General Installation - OSX


**Libraries

*[most of the libraries can be compiled using Cmake(compatible with MacOS)]

* [MacPorts](https://www.macports.org/install.php) This is a open-source community initiative that can help installing libraries, in this case, libraries that do not have a direct Mac version.
* [boost](https://www.boost.org/doc/libs/1_50_0/doc/html/quickbook/install.html) Then follow the instructions here to set up the boost library(still testing)




#### General Installation - Linux
**TODO** - Contributions Welcome


