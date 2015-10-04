Welcome to the network-game wiki!

[Player Movement Algorithm](wiki/Algorithms)

[Development Roadmap](wiki/Roadmap)

Instructions for running the client on Windows

Install Visual C++ Express

Follow the steps at https://help.github.com/articles/set-up-git/ to install git.
However, download Git for Windows instead of GitHub for Windows

Checkout the code using 
Install Allegro
---------------

Windows 7
---------

http://wiki.allegro.cc/index.php?title=Allegro_5#Windows
Extract the directory and rename it allegro, so that bin, include, and lib are inside it.
Copy allegro to the root of your C: drive.

Find the Debug directory in the VC++ project directory. (You may have to try compiling the project to create the directory)
Copy allegro-5.0.8-monolith-md-debug.dll from C:\allegro\bin to that directory.

If the latest version of allegro is no longer 5.0.8, the project properties will have to be updated accordingly.

Direct Allegro Download Link: https://www.allegro.cc/files/

Ubuntu
------

http://wiki.allegro.cc/index.php?title=Ubuntu_and_Allegro_5

Use ccmake instead of cmake. Install it using "sudo apt-get install cmake-curses-gui".
Then, run "ccmake -DCMAKE_INSTALL_PREFIX=/usr .."
When using ccmake, enable static libraries by toggling the shared flag to OFF.

OSX
------

http://wiki.allegro.cc/index.php?title=Install_Allegro5_From_GIT/OSX

// mentions prereqs for some required parts of allegro (like alegro_ttf)
http://stefanhendriks.wordpress.com/2013/01/11/getting-started-with-allegro-5-1-on-mac-os-x-10-8-xcode-4-5-and-homebrew/