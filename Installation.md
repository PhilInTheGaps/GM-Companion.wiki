# Since Beta 3.0:  

## Windows:  
[Download](https://github.com/PhilInTheGaps/GM-Companion/releases) the version according to your system.    
For Windows you can choose either an installer or a zip file. If you choose the installer, just follow the instructions and you should be ready to go. When choosing the archive, you simply have to unpack everything and start the program by executing GM-Companion.exe  

## Ubuntu: 
**Disclaimer:** *I do not know if the GM-Companion runs on Debian or other Debian based distributions as I have never tested it. Theoretically it could be possible to compile and run the program even on GNU/Linux distributions that are not Debian based, as Qt5 is available for those systems as well. If anyone wants to try it, feel free to clone this repository and experiment with it!*  

Beta 3.1 is available in a Launchpad repository for amd64 based Ubuntu versions since Ubuntu 16.10.  
Beta 3.2 will be available for nearly all possible systems since Ubuntu 15.04, including amd64, i386, arm64, armhf and ppc64el.
 
Open a terminal and type  
`sudo add-apt-repository ppa:rophil/gm-companion`  
to add the repository to your system.  
Then update the list of available software by typing  
`sudo apt-get update`  
and when it's done type  
`sudo apt-get install gm-companion`  
to install the program.

# Beta 2.9.1 and earlier:

_Using these versions is not recommended! They are not stable and sometimes require way too much memory._

Since the programm is written in Java it _should_ run on every system, but it requires Oracle Java and does not work with OpenJDK. Just download and run the .jar file.  
For Windows users a .exe file is available as well.