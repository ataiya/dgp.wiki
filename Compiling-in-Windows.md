# External Dependencies
DGP has the following external dependencies:

* [CMake](https://cmake.org/download/): used to build everything.
* [GLEW](http://glew.sourceforge.net/): used for OpenGL extensions.
* [GitHub Desktop Client](https://desktop.github.com/): used for version control.
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page): vector and matrix library.
* [GLFW3](http://www.glfw.org/): used for windowing and OpenGL contexts.

The recommended IDE for Windows is the following:

* [Visual Studio Community 2015](https://www.visualstudio.com/downloads/download-visual-studio-vs)

# Compiling
First, download the code for the labs. Go to [the DGP GitHub page](https://github.com/ataiya/dgp), click "Clone or download", then "Open in Desktop". By default, this will download the code to your `Documents\GitHub` folder.

Once you have the code, use the CMake GUI to build. Make sure you enter the following:

* Under "Where is the source code:" enter the path to where you downloaded the code base.
    * For example, `C:\Users\nlgui\Documents\GitHub\dgp`
* Under "Where to build the binaries:" enter the folder where the build will be outputted.
    * For example, `C:\Users\nlgui\Documents\GitHub\dgp-build`

Once you enter this, hit "Configure". A dialog will pop up asking for the tool chain. Select Visual Studio 2015 Win64.

CMake will then prompt you asking for the include directories and libraries for the third party dependencies mentioned at the start of this tutorial. For example, it might ask you for `GLEW_INCLUDE_DIR` or `GLEW_LIBRARY`. After having supplied the include and library paths for all dependencies that CMake complains to you about, hit "Configure" and "Generate" in the CMake GUI. For more information on setting up these libraries, see the section below "Tutorial: Installing Windows Libraries".

## Tutorial: Installing Windows Libraries

Allow me to digress for a moment. In general, Windows C/C++ libraries are distributed in three parts:

1. Include files (`.h` and `.hpp` files)
2. Static libraries (`.lib` files)
3. Dynamic libraries (`.dll` files)

### Their Purposes
* The include files allow you to `#include` the interface to use the library from your code.
    * Some libraries are "header-only", which means that their code is fully contained in their headers, and no static or dynamic library is needed.
* The static libraries are passed to the linker at compilation time and allow the functions used in your code to be matched to the library's function definitions.
* The dynamic libraries provide the implementation of the functions, which are loaded at runtime, and must be present in the working directory of your executable.

### Hooking up libraries to CMake
* When CMake asks you for a library's `*_INCLUDE_DIR` path, you should point it to the folder containing the include files of the library. Libraries often have a folder named "include" for this purpose.
* When CMake asks you for a library's `*_LIBRARY` path, you should point it to the `.lib` file that came with the library's download. This is usually present in a `lib` folder.
* If a library uses `.dll` files, those will usually be present in a `bin` directory, and you'll have to copy those dlls into your project directory if you get any "DLL not found" errors when you run your projects.

*Warning*: Some libraries distribute both a 32-bit and 64-bit version of their `.lib` and `.dll`, and it's important to be consistent in choosing which one to use. For this course, use the 64-bit versions for everything.

# Running a Project
Inside the build directory you provided there should be a Visual Studio solution all set up and ready for you. Open the solution file (`.sln`) with Visual Studio, then right-click on the project you want to run and select "Set as startup project". From there, click the green arrow at the top of Visual Studio to run the project.