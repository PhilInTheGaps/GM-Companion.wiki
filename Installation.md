# Using an Installer or a prebuilt package

## Windows:  
[Download](https://github.com/PhilInTheGaps/GM-Companion/releases) the version according to your system.    
For Windows you can choose either an installer or a zip file. 

If you choose the installer, just follow the instructions and you should be ready to go. When choosing the archive, you simply have to unpack everything and start the program by executing GM-Companion.exe  

## Ubuntu: 
Open a terminal and type  

`sudo add-apt-repository ppa:rophil/gm-companion`  

to add the repository to your system.  
Then update the list of available software by typing  

`sudo apt-get update`  

and when it's done type  

`sudo apt-get install gm-companion`  

to install the program.

# Building from Source Code

## General Instructions

### Step 1:

Go to the [downloads page](https://github.com/PhilInTheGaps/GM-Companion/releases) and download the source code as an archive or clone the repository and unpack everything.

### Step 2:

Make sure you have [Qt5](https://www.qt.io/) installed.

On Ubuntu Qt is available through the package manager and the required packages can be installed through the following console command:

`sudo apt-get install qtbase5-dev qt5-default qttools5-dev qttools5-dev-tools qtmultimedia5-dev libqt5opengl5-dev qtscript5-dev libqt5webkit5-dev libqt5x11extras5-dev libqt5xmlpatterns5-dev qtdeclarative5-dev libqt5core5a libqt5multimedia5 libqt5multimedia5-plugins libqt5network5 libqt5opengl5 libqt5script5 libqt5scripttools5 libqt5sql5, libqt5webkit5 libqt5widgets5 libqt5x11extras5 libqt5xml5 libqt5xmlpatterns5 libqt5gui5`

Maybe not all of them are actually required but I find it difficult to find out which packages are not necessary and those work for me...

### Step 3:

Go to the directory you unpacked everything into and run QMake to create a makefile.

`qmake`

Run make to actually build the program.

`make`

An executable called "gm-companion" should have been generated.

**If this did not work or I got something wrong, please contact me and tell me. I am far from being an expert at this...**