# External Dependencies
Due to the nature of the different Linux distros, there is no universal way of installing all of the dependencies for dgp. Basically, you need to execute the following:

GLFW3 is available in apt-get!! 
```
sudo apt-get install git
sudo apt-get install cmake
sudo apt-get install libeigen3-dev
sudo apt-get install libglew-dev
sudo apt-get install libglfw3-dev
```

# Compiling and running the Code
First, in a terminal, enter the following:

```
user@host:~$ git clone https://github.com/ataiya/dgp.git
user@host:~$ mkdir dgp-build && cd dgp-build               % shadow-build folder
user@host:~/dgp-build$ cmake ../dgp                        % assembles the build system
user@host:~/dgp-build$ make -j4                            % compiles the program 
user@host:~/dgp-build$ ./hw0_cpp/hw0_cpp                   % executes the helloworld
```