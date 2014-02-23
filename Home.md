Welcome to the network-game wiki!

[Player Movement Algorithm](wiki/Algorithms)

Instructions for running the client on Windows

Install Visual C++ Express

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