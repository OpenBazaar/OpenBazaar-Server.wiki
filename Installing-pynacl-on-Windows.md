## Notes:

This is a work in progress wiki for installing pynacl library on Windows. These instructions have been tested on:
* Windows 8.1 Professional

## Instructions

* Get Visual C++ for Python 9.0 ([http://download.microsoft.com/download/7/9/6/796EF2E4-801B-4FC4-AB28-B59FBF6D907B/VCForPython27.msi](http://download.microsoft.com/download/7/9/6/796EF2E4-801B-4FC4-AB28-B59FBF6D907B/VCForPython27.msi))
* Download libsodium-msvc-1.0.3.zip ([https://download.libsodium.org/libsodium/releases/libsodium-1.0.3-msvc.zip](https://download.libsodium.org/libsodium/releases/libsodium-1.0.3-msvc.zip)
* Make a copy and rename the following files:
  * &lt;libsodium-1.0.3-msvc&gt;/x64/Release/v110/dynamic/libsodium.dll -> sodium.dll
  * &lt;libsodium-1.0.3-msvc&gt;/x64/Release/v110/dynamic/libsodium.lib -> sodium.lib
* Copy &lt;libsodium-1.0.3-msvc&gt;/x64/Release/v110/libsodium.dll C:\Python27\Lib\site-packages\PyNaCl-0.3.0-py2.7-amd64.egg\nacl\_lib
* Download these two files and put them in lib sodium-msvc-1.0.3\include
  * http://msinttypes.googlecode.com/svn/trunk/inttypes.h
  * http://msinttypes.googlecode.com/svn/trunk/stdint.h
* set INCLUDE=&lt;libsodium-1.0.3-msvc&gt;/include
* set LIB=&lt;libsodium-1.0.3-msvc&gt;\x64\Release\v110\dynamic
* set SODIUM_INSTALL=system
* In the pynacl folder:
  * python setup.py build
  * python setup.py install
