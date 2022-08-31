# Log files

When an issue arises or the sofware does not work as expected, please submit an issue and supply the following two files:
1. Log.txt
1. XPPython3.log

Both files are available in X-Plane installation directory.

# Apple M1

X-Plane 11 is intel code. So you have to use Intel code all the way.
Python will link libraries with intel code.

First, you have to install libhidapi FOR INTEL, not for Apple M1 arm64.
To do so, such on the web how to install 2 versions of brew, one for intel, one for arm64.
Install libhidapi in both. There is, unfortunately, no universal hidapi library.

Second, the Python `streamdeck` package will fail locating libhidapi.dylib.
I modified the source code of the package and hardcoded the path to the library.
Don't forget to supply the path to the intel version of the library.
Ugly, but works.

Hopefully, X-Plane 12 will have a Apple M1 native version and all these complications will vanish.
Others may appear.

