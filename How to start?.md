Thinking how to install this piece of junk and get to know what the hell it does?
Luckily Aja uses CMake to make your life simpler.

Before you read further, Aja team(for now myself!) assumes that you are a big time geek in Linux, if not don't hesitate to be a one.

# **In Ubuntu 12.04+**
## Packages Required
    $ sudo apt-get install git
    $ sudo apt-get install cmake
    $ sudo apt-get install cmake-gui

## Download
Go to your Area51 and give this command

     $ git clone https://github.com/Mageswaran1989/aja/

## Build
    $ cd aja
    $ mkdir build 
    $ cd build
    $ cmake ../ or cmake-gui ../
    $ make
    $ cd example

