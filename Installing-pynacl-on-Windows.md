## Notes:

This is a work in progress wiki for installing pynacl library on Windows. These instructions have been tested on:
* Windows 8.1 Professional

## Instructions

* Get Visual C++ for Python 9.0
* Download libsodium-msvc-1.0.3.zip
* Download these two files and put them in lib sodium-msvc-1.0.3\include
  * http://msinttypes.googlecode.com/svn/trunk/inttypes.h
  * http://msinttypes.googlecode.com/svn/trunk/stdint.h
* set INCLUDE=<libsodium-1.0.3-msvc>/include
* set LIB=<libsodium-1.0.3-msvc>\x64\Release\v110\dynamic
* set SODIUM_INSTALL=system
* In the pynacl folder:
  * python setup.py build
  * python setup.py install
