## Setting Up Your Development Environment

To start development on Soul Engine, you first need to set up the environment you want to develop with.  While we are currently working on making Soul Engine a cross-platform CMAKE project, currently only [Visual Studio 2017](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15) is supported.

## Installing Dependencies
In order to use Soul Engine you will have to download and install some dependencies.  Most of these dependencies will be automatically managed once the CMAKE project is completed, but currently all dependencies must be met manually.

### Source Dependencies
* [GLFW](https://github.com/glfw/glfw)
* [GLM](https://github.com/g-truc/glm)
* [stb_image.h](https://github.com/nothings/stb)
* [GLEW](https://github.com/nigels-com/glew)
* [tinyobjloader](https://github.com/syoyo/tinyobjloader)

#### To add these to the project
1. Clone the repositories to your computer.
1. To add these to your VS project, go to `Project -> PROJECT_NAME Properties... -> Configuration Properties -> C/C++ -> General -> Additional Include Directories` and add the cloned folders for each repository.

### Boost
* [Boost](https://github.com/boostorg/boost)
     * [Windows Binaries - Visual Studio](https://sourceforge.net/projects/boost/files/boost-binaries/1.65.1/)
     * [Building Boost](https://github.com/boostorg/boost/wiki/Getting-Started)

The Boost libraries consist of both a source and executable component.  The source component can be cloned from the 'Boost' link above.  The binaries for boost can be downloaded on Windows for the Microsoft Visual C++ (MSVC) compiler (i.e. Visual Studio's compiler).  Select the [MSVC 14.1 64-bit binaries](https://sourceforge.net/projects/boost/files/boost-binaries/1.65.1/boost_1_65_1-msvc-14.1-64.exe/download) (this corresponds to Visual Stiudio 2017).  The 32-bit binaries can also be downloaded but are not recommended, as this will require building a 32-bit project.

Boost for other platforms can be built using the method detailed at the above link 'Building Boost'.

#### To add boost to the project
1. In your VS project, go to `Project -> PROJECT_NAME Properties... -> Configuration Properties -> C/C++ -> General -> Additional Include Directories` and add your `boost_1_65_1` folder.
1. In Property Pages window, go to `Configuration Properties -> Linker -> General -> Additional Library Directories` and add your `boost_1_65_1/lib64-msvc-14.1` folder.
    1. If you are building boost yourself, replace `boost_1_65_1/lib64-msvc-14.1` with the directory of the built boost library files.
1. **If you're using the 64-bit binaries,** exit the Property Pages window and find the Soultion Platforms box in the toolbar.
    1. If you have an x64 build target, select it.
    1. Otherwise, click the arrow and select `Configuration Manager -> Active Solution Platform -> New` and create an x64 build.

### Binary Dependencies
* [CUDA 8.0](https://developer.nvidia.com/cuda-toolkit)
* [OPEN CL](http://developer.amd.com/amd-accelerated-parallel-processing-app-sdk/)
* [Vulkan](https://vulkan.lunarg.com/sdk/home)

Download the installer for your operating system and install each of these.

## Example Usage
With the project set up, you can now begin developing using Soul Engine.  Take a look at the example below:


``` C++

#include "SoulCore.h"

int main()
{
	SoulInit();

	EventManager::Listen("Input", "ESCAPE", [](keyState state) {
		if (state == RELEASE) {
			SoulSignalClose();
		}
	});

	//create a Window
	GLFWwindow* win=SoulCreateWindow(0, 0.95f, 0.95f);

	Material* whiteGray = new Material();
	whiteGray->diffuse = glm::vec4(1.0f, 0.3f, 0.3f, 1.0f);
	whiteGray->emit = glm::vec4(0.0f, 0.0f, 0.0f, 1.0f);

	Scene* scene = new Scene();
	AddObject(scene, glm::vec3(0, 0, 0), "Rebellion.obj", whiteGray);

	SubmitScene(scene);

	SoulRun();

	return 0;
}
```

## Documentation
Check out the [wiki](https://github.com/Synodic-Software/Soul-Engine/wiki) for more documentation and examples of how to use Soul Engine!