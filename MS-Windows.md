# Prerequisites
You will need:
* Fortran compiler (recommended is gfortran 4.6 or higher: included in MinGW [[http://sourceforge.net/projects/mingw]])
* CMake [[http://www.cmake.org/cmake/resources/software.html]]
* GTK+ 
    * official version: GTK+ 2.24 [[http://www.gtk.org/download/win32.php]] (for testwin32gtk2 branch)
    * GTK+ 3.6.1 [[http://www.tarnyko.net/dl/]] (for testwin32gtk3 branch)
* sed [[http://sourceforge.net/projects/gnuwin32]]
* PLplot [[http://sourceforge.net/projects/plplot]] (optionally)

# Install script
You can install the dependencies manually or you can use the win32_install.bat script (only in the testwin32gtk* branches) for a semiautomatic installation (except PLplot). The latter requires only wget ([[http://gnuwin32.sourceforge.net/packages/wget.htm]]) and PLplot to be installed manually.

# PLplot
Windows binaries of PLplot are not distributed. Therefore you have to build your own binaries (after installation of MinGW and Cmake):
* download from [[http://sourceforge.net/projects/plplot]] (latest version is 5.9.9)
* extract the archive
* cd to the extracted archive folder
* `mkdir build`
* `cd build`
* `cmake -DCMAKE_INSTALL_PREFIX=<installation directory> -DCMAKE_C_COMPILER=gcc -G "MinGW Makefiles" ..` (be careful to use NO space in `<installation directory>`, e.g. C:\Program Files\PLplot will not work!!!)
* `mingw32-make`
* `mingw32-make install`
* add `<installation directory>\bin`, `<installation directory>\lib` and `<installation directory>\lib\plplot5.9.9\driversd` to PATH
* add `<installation directory>\lib\pkgconfig` to PKG_CONFIG_PATH

# Known Problems and solutions
* GTK libraries not found after installation: Do you have spaces in the installation directory name? (e.g. C:\Program Files\GTK will not work!!!) - Reinstall GTK+ in a directory without spaces.
* Some GTK+ symbols are not found by the linker: Do you have older libgtk versions in PATH before the current version (installed by some other software, e.g. Graphviz)? - Prepend the directory with the current GTK+ libraries to PATH.

# Status
gtk-fortran was successfully tested on the following Windows platforms:
* Windows 7 (32 bits) with gfortran 4.6.0 20110115 (experimental) and the dll of GTK+ 2.22.1, put in the src directory. 
* Windows XP SP3 (32 bits) with gfortran 4.7.2-1 and GTK+ 2.24
* Windows XP SP3 (32 bits) with gfortran 4.7.2-1 and GTK+ 3.6.1

You can also use the (unmaintained) test.bat script to compile all the libraries and examples.

Although the aim of gtk-fortran is to be cross-platform, its developers are mainly working under linux, so do not expect excessive support with this platform. If you are a Windows developer, your help would be highly appreciated. 

You can read this interesting page about using ["GTK-Fortran with Code::Blocks IDE"](http://darmar.vgtu.lt/notes/10-gtk-fortran) under Windows 7 64bits, and also [Creating a GUI using GTK3 and gtk-fortran](https://fortrandev.wordpress.com/2014/05/25/creating-a-gui-using-gtk3-and-gtk-fortran/). See also the Fortran Tools document in the Useful links section.

# Build GTK+3 branch with MSYS2-MINGW64 and CMake (PLplot not working yet)
* download, install and update [MSYS2](http://www.msys2.org/) 
* install the following packages via MSYS2-MSYS shell:
  * build tools: `pacman -S mingw-w64-x86_64-toolchain base-devel`
  * GTK+3 and dependencies: `pacman -S mingw-w64-x86_64-gtk3`
  * PLplot: `pacman -S mingw-w64-x86_64-plplot` (optional)
  * Doxygen: `pacman -S mingw-w64-x86_64-doxygen` (optional)
  * cmake: `pacman -S mingw-w64-x86_64-cmake`
* start MSYS2-MINGW64 shell
* download gtk-3-fortran: `wget https://github.com/vmagnin/gtk-fortran/archive/gtk3.tar.gz`
* extract gtk-3-fortran files: `tar -xvzf gtk3.tar.gz`
* `cd gtk-fortran-gtk3`
* change line 60 in src/gtk-sup.f90 to `integer, parameter :: type_kind=c_size_t` (see [issue 99](https://github.com/jerryd/gtk-fortran/issues/99))
* change line 48 in examples/gio_demo.f90 to `integer(kind=c_size_t) :: ncput, nchars`  (see [issue 99](https://github.com/jerryd/gtk-fortran/issues/99))
* `mkdir build`
* `cd build`
* generate make files with cmake: `cmake -G "MSYS Makefiles" -D EXCLUDE_PLPLOT=Y ..` (default on msys or mingw is "NMake Makefiles", PLplot not working yet)
* `make`