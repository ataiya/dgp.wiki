This is how to compile the project **in the lab**. All libraries have been pre-installed for you.
**note:** The example below uses the unix home folder, but I recommend you to use the network home folder you can find in ```/Volumes/YOUR_USERNAME```

## Compiling and running in QtCreator (OSX, ECS 453)
Note the ```CMakeLists.txt``` file that you need to open is the one in the root folder of the project (not the subfolders).
- **note** if QtCreator asks you for the path of cmake type in ```/usr/local/bin/cmake``` and press enter.
- **clarification** QtCreator!=Qt, as QtCreator is a simple cross-platform IDE for C++ development. You can download without having to download the massive Qt libraries (>1GB)

```
~: git clone https://github.com/ataiya/dgp.git
```

You can then open your project in the QtCreator IDE with either:
```
~/dgp: open -a "Qt Creator" dgp/CMakeLists.txt 
~/dgp: qtcreator dgp/CMakeLists.txt
```

- Run the CMake UI (will be w/o errors)
- Build (Hammer shaped icon)
- Run (Green triangle icon)

If the UI asks where cmake is, (in the lab) it will be located here:
```
/usr/local/bin/cmake
```

## Compiling from the command line (for the Emacs/VIM gurus)
```
~: git clone https://github.com/ataiya/dgp.git
~: mkdir dgp-build
~: cd dgp-build
~/dgp-build: cmake ../dgp
~/dgp-build: make
```