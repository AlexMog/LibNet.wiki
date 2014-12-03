The library is actually compatible only with Unix systems. We are working on the windows verson soon.

# Install the library on Linux

Before installing the library, you will need to install some requirements.

`sudo apt-get update;sudo apt-get install cmake g++ git`


After, you have to clone the library git directory.

`git clone https://github.com/AlexMog/LibNet.git`


Then, create a directory named "build" in the new directory created by git.

`cd LibNet && mkdir build && cd build`


Generate the makefile with cmake.

`cmake ..`


Make and install the library.

`make && sudo make install`


if you have a linking error with the library, use this command.

`sudo ldconfig`




You're done with the installation! Enjoy the library!