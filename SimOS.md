SimOS is not really an OS in my opinion, it is more of a program selection GUI. This program is still under active development so anything here can and will change.

SimOS - Main file, defines the system API. Can be run with "-safe" to start in safemode.  
registry - Stores settings a la the Windows registry (but a lot less complex).  
startup(folder) - Anything in this folder is run by SimOS before opening the program selection menu.  
programs(folder) - Contains SimOS' programs:  
* fileMgr - File manager, can't do operations on folders yet. Can be run with "-select", and it will return the path to a user selected file.
* control - Control panel, new features will be added as time progresses.
* installer - Installs SimOS from a disk. Will not run unless on a disk. 
* view - File viewer, kinda crappy. Might get rid of it.  
* apt - Incomplete application manager. Currently only a command line tool. 
* apt-host - APT server hoster. Place apps in /apt-share/. May add something to automatically format them.