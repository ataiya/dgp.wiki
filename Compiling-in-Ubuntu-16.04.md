# External Dependencies
Due to the nature of the different Linux distros, there is no universal way of installing all of the dependencies for dgp. Basically, you need to install the following:

* [CMake](https://cmake.org/download/): used to build everything.
* [GLEW](http://glew.sourceforge.net/): used for OpenGL extensions.
* [Git](https://git-scm.com/downloads): used for version control.
* [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page): vector and matrix library.
* [GLFW3](http://www.glfw.org/): used for windowing and OpenGL contexts.

GLFW3 is available in apt-get!! 
```
sudo apt-get install libglfw3-dev
```


# Compiling the Code
First, in a terminal, enter the following:

```{.sh}
git clone https://github.com/ataiya/dgp.git /path/to/dir
cd /path/to/dir
mkdir build
cd build
cmake ..
make
```

To see a list of available generators, in which case you can type `cmake -G "Gen-Name"`.