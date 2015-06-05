
### Why Aja uses **Ubuntu** and not **Windows**? 
Find out yourself by spending some time in setting up your machine/computer with Ubuntu and running this library. Are you a big fan of **Windows development environment** and wanted Aja support on it, be the first one to share it!  

Check the official [Ubuntu](http://www.ubuntu.com/) website! Founded by millionaire [Mark Shuttleworth](http://en.wikipedia.org/wiki/Mark_Shuttleworth) and funded by Canonical Ltd.

### Which version to use?  
Two versions to choose from [12.04 LTS](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-desktop-amd64.iso) or [14.04 LTS](http://releases.ubuntu.com/14.04/ubuntu-14.04-desktop-amd64.iso). 
Which is an ISO image, use some popular ISO burner available in the market or use `Start up Disk Creator`(from existing Ubuntu) to create a USB/DVD installer.

### Installation  
Change your BIOS order of boot, to load the image from USB/DVD.  
Follow the on-screen instruction to install a new copy of Ubuntu in your machine.  

### Dual Boot  
Ubuntu official links click [here](https://help.ubuntu.com/community/WindowsDualBoot) or [here](http://askubuntu.com/questions/221835/installing-ubuntu-on-a-pre-installed-windows-8-64-bit-system-uefi-supported).   
What the hell is this? I got your mind voice! The best way is to use Youtube, this time for some techie stuff.
- [Dual boot](https://www.youtube.com/results?filters=year&search_query=windows+%2B+ubuntu+dual+boot&lclk=year) 
- [Windows + VMware + Ubuntu](https://www.youtube.com/results?filters=year&lclk=year&search_query=windows+%2B+vmware+%2B+ubuntu) 

### Internet  
Make sure you have a means to connect your machine to Internet.
- If you have a Ethernet connection well and good, go a head. 
- If you have data card, make sure that is Linux compatible and again use **Google** guru for setting up your device. 
_**For first time users it is highly recommended to use Ethernet connection, the traditional one!**_
  
### Good to go  
With Ubuntu installed and internet connection in place, go to StartMenu and type `Terminal` or `Ctrl + T` and execute the following commands

`sudo apt-get update`  
`sudo apt-get install build-essential`  
`sudo apt-get install openssh-server`  
`sudo apt-get install g++`  
`sudo apt-get install git`  
`sudo apt-get install ant`  
`sudo apt-get install cmake` 
`sudo apt-get install python-pip` 
`sudo apt-get install ipython-notebook`    

`sudo apt-get install freeglut3-dev`  
`sudo apt-get install openjdk-7-jre`  
`sudo apt-get install openjdk-7-jdk`  

`sudo apt-get install ia32-libs`  
`sudo apt-get install package-name:i386`   

`sudo apt-get install cmake-gui`  
`sudo apt-get install doxygen`  
`sudo apt-get install doxygen-gui`  

`sudo apt-get install graphviz`    
`sudo apt-get install p7zip-full`   
  
`sudo apt-get install nedit vim gedit-plugins`     
`sudo apt-get install r-base`  
`sudo apt-get install texlive-full`  
`sudo apt-get install texmaker`  

`sudo apt-get install tinyxml*`  

`sudo apt-get install maven`  
`sudo apt-get install scala`  

`sudo apt-get install libgfortran3`  
`sudo apt-get install jblas`  
`sudo pip install wget`  

- For Java JRE/JDKs  
http://www.wikihow.com/Install-Oracle-Java-JDK-on-Ubuntu-Linux  
https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get  


##### Installing OpenCL Drivers for NVidia Cards
`sudo dpkg -i cuda-repo-ubuntu1404_6.5-14_amd64.deb`  
`sudo apt-get update`  
`sudo apt-get install cuda`  
`echo "CUDA_HOME=/usr/local/cuda-6.5" > ~/.bashrc`  
`echo "LD_LIBRARY_PATH=${CUDA_HOME}/lib64 > ~/.bashrc`    
 
`echo "PATH=${CUDA_HOME}/bin:${PATH} > ~/.bashrc`   
`export PATH > ~/.bashrc`   
`cuda-install-samples-6.5.sh  ~`   
`cd ~/NVIDIA_CUDA-6.5_Samples`  
`make`  

## Tools Used
[Latex](http://www.latex-project.org/)  
[CMake](http://www.cmake.org/)  
[Doxygen](http://www.stack.nl/~dimitri/doxygen/)  
[RStudio](http://www.rstudio.com/)  

## Library Setup
[Weka](http://www.cs.waikato.ac.nz/ml/weka/downloading.html)  
[Deeplearning4j](http://deeplearning4j.org/gettingstarted.htm)  
[Mahout](http://mahout.apache.org/developers/buildingmahout.html)   
[Try1](https://chameerawijebandara.wordpress.com/2014/01/03/install-mahout-in-ubuntu-for-beginners/)  
https://github.com/apache/mahout  
Spark  
https://github.com/apache/spark  


## Environment Variables   
**vim ~/.bashrc**   
export CUDA_HOME=/usr/local/cuda-6.5  
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64/  
PATH=${CUDA_HOME}/bin:${PATH}  
export PATH  
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/usr/local/lib/  
export OPENCL_INCLUDE_DIRS=/usr/local/cuda/include/  
export OPENCL_LIBRARIES=/usr/local/cuda/lib64/  
export OPENCL_INCLUDE_DIR=/usr/local/cuda/includei/  
export OPENCL_LIBRARY=/usr/local/cuda/lib64/libOpenCL.so  
export JAVA_HOME="/usr/lib/jvm/java-7-openjdk-amd64"  
PATH="$JAVA_HOME/bin:/opt/mahout/bin:$PATH"    

**vim ~/.vimrc**   

`cp aja/tools/vimrc ~/.vimrc`   

## Why LTS?  
**From Ubuntu**  
LTS is an abbreviation for “Long Term Support”.  
We issue a new desktop and server release every six months. That means you'll always have the latest and greatest applications that the open source world has to offer. Ubuntu is designed with security in mind. You get free security updates for at least 18 months on the desktop and server.  
With the Long Term Support (LTS) version you get three years support on the desktop, and five years on the server. There is no extra fee for the LTS version, we make our very best work available to everyone on the same free terms. Upgrades to new versions of Ubuntu are and always will be free of charge.