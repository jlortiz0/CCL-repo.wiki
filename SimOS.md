SimOS is not really an OS in my opinion, it is more of a program selection GUI. This program is still under active development so anything here can and will change.

SimOS - Main file, defines the system API. Can be run with "-safe" to start in safemode.  
registry - Stores settings a la the Windows registry (but a lot less complex).  
registry.disk - Registry for install disks.  
startup(folder) - Anything in this folder is run by SimOS.  
* diskGreet - Greeting for install disks
programs(folder) - Contains SimOS' programs:
* fileMgr - File manager, can't do operations on folders yet. Can be run with "-select", and it will return the path to a user selected file.
* control - Control panel, new features will be added as time progresses.
* installer - Installs SimOS from a disk. Will not run unless on a disk.  
* help - Quick little help widget, may be removed later.
* apt - Incomplete application manager. Currently only a command line tool.  
* apt-host - Incomplete APT server hoster.