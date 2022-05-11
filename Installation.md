# Installing and building gtk-fortran

## Git branches and tagged releases

The main developments are now made on the gtk4 branch. The gtk3 branch can still receive bug fixes. The gtk2 branch is not maintained anymore.

To know which GTK and GLib versions were used to generate gtk-fortran, read the VERSIONS file of that branch. If the GTK version on your system is older, you should have no problem because deprecated functions are removed only in the next major versions of GTK. But in GLib, deprecated functions are sometimes removed from one minor version to another, which can prevent building gtk-fortran on your machine. In that case, you can test an older release by choosing one in the "Switch branches/tags" selection window. We create a new release each time the `cfwrapper.py` script is used to wrap a new GTK version.

Note also that you can install on your system several gtk-fortran major versions, for example gtk-3-fortran and gtk-4-fortran.

## Requirements and dependencies

You need:

* a modern Fortran compiler (Fortran 2008 standard), for example GFortran which is mainly used to develop gtk-fortran. See the [Fortran-lang.org compilers page](https://fortran-lang.org/compilers/) for other compilers.
* The GTK development files,
* A build system: either CMake (version>=3.7) and pkg-config (or `pkgconf`) to build and install the whole library, or the Fortran Package Manager [fpm](https://fpm.fortran-lang.org/) to use gtk-fortran as a dependency.

Remarks:

* If you want to build the PLplot examples, you need the PLplot development files (PLplot>=5.13) and the PLplot Cairo driver. If PLplot was not compiled with the Fortran compiler you use, you can not build those examples.
* A few programs in the project use the `g_get_os_info()` function introduced in GLib 2.64, but they are not essential and you can ignore them with `$ make -i` if your GLib is older.

## Downloading gtk-fortran
If you have a github account, you can simply clone the repository using git:

`$ git clone git@github.com:vmagnin/gtk-fortran.git`

else you can use git with https:

`$ git clone https://github.com/vmagnin/gtk-fortran.git`

or you can click in your browser on the _Code_ tab (top left), then click on the _Clone or download_ button on the right, then click on _Download ZIP_ and extract the files in your home directory.

If you don't want to build and install the whole gtk-fortran project with CMake, you can just use gtk-fortran as a fpm dependency by putting in the `fpm.toml` manifest of your project the local path to gtk-fortran:

```toml
[dependencies]
gtk-fortran = { path = "../gtk-fortran" }
```

Your project can then be built and run very simply:

```bash
$ fpm run
```

See the tutorial [How to use fpm to build a gtk-fortran project](https://github.com/vmagnin/gtk-fortran/wiki/Tutorial-5) for more information.

But first, you will of course need to install the GTK development files, as stated in the next section. 

## Linux
In a Debian based distribution like Ubuntu you need:
```bash
$ sudo apt install gfortran libgtk-4-dev
```

Depending on your distribution, you may also need other packages, for example the development files for other GTK libraries like GDK, GdkPixbuf, Cairo, Pango, ATK, GLib, GObject, GIO...

If you want to use PLplot in gtk-fortran:
```bash
$ sudo apt install libplplot-dev plplot-driver-cairo
```

Now, the best way to fully build gtk-fortran and install its libraries on your system is to use CMake:
```bash
$ sudo apt install cmake
```

You can then build the project from its top-level directory by typing:
```bash
$ mkdir build
$ cd build
$ cmake ..
$ make
$ sudo make install
```

CMake variables are set by using the syntax `-D <variable>=<value>`. Useful CMake variables that are specific to gtk-fortran are:
* `NO_BUILD_HL` Set this to disable building the High Level sub-library (includes PLplot and sketcher).
* `EXCLUDE_PLPLOT` Set this to disable building the PLplot integration even if PLplot is found: `-D EXCLUDE_PLPLOT=true`. It is necessary if PLplot was not compiled with your Fortran compiler.
* `INSTALL_EXAMPLES` Set this to install the source code of the examples into   `${CMAKE_INSTALL_DATAROOTDIR/gtk-fortran/examples<gtkversion>`, this would for example be useful if you were making a binary package of gtk-fortran.
* `NO_BUILD_EXAMPLES` Set this to prevent compiling the example programs, also mostly useful for packagers.

See [[CMake basics]] for other useful options and advices.

### Testing gtk-fortran

You can test gtk-fortran by running each example in the `build/examples` and `build/plplot` directories:

```bash
$ cd examples
$ ./gtkhello
```

or you can use CTest to launch and test all the examples sequentially (see [[CMake basics]]).

### Compiling your own programs

On Linux and Unix systems the build system generates a pkg-config file and installs it. So building a single source file application should be as simple as:

    $ gfortran my_app.f90 $(pkg-config --cflags --libs gtk-4-fortran)

If you have made a default install to `/usr/local` you _may_ need to run:
    `export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`
(Or
    `setenv PKG_CONFIG_PATH /usr/local/lib/pkgconfig`
if you use csh or one of its derivatives). This will depend on your distribution, Ubuntu looks there by default, Pardus and Manjaro don't. With Fedora, you need `export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig/`.

If you use PLplot, don't forget to add its packages in the `pkg-config` command:

    $ gfortran my_plplot_app.f90 $(pkg-config --cflags --libs gtk-4-fortran plplot plplot-fortran)

## Windows
A first solution is to use WSL: in that [user post](https://github.com/vmagnin/gtk-fortran/issues/231), you will find some information on how to use gtk-fortran in a WSL2 Ubuntu installation and how to configure MS Visual Studio Code.

Another solution is to use MSYS2-MINGW64:

* Download, install and update it as explained on the site [MSYS2](http://www.msys2.org/)
* Install the following packages via the MSYS2-MSYS shell:
  * build tools: `$ pacman -S mingw-w64-x86_64-toolchain base-devel`
  * cmake and git: `$ pacman -S mingw-w64-x86_64-cmake git` (it will also install openssh and vim)
  * GTK and dependencies: `$ pacman -S mingw-w64-x86_64-gtk4` (or gtk3)
  * PLplot: `$ pacman -S mingw-w64-x86_64-plplot mingw-w64-x86_64-qhull mingw-w64-x86_64-libgd` (optional)
* Your MSYS2 directory size will be around 2 Gio.
* Start the MSYS2-MINGW64 shell.
* Install gtk-fortran either by downloading and extracting the .tar.gz:
  * `$ wget https://github.com/vmagnin/gtk-fortran/archive/gtk4.tar.gz`
  * `$ tar -xvzf gtk4.tar.gz`
  * `$ cd gtk-fortran-gtk4`
* Or using git:
  * `$ mkdir .ssh`
  * Copy your key `id_rsa` in the `.ssh` directory.
  * `$ git clone git@github.com:vmagnin/gtk-fortran.git`
  * `$ cd gtk-fortran`
* `$ mkdir build && cd build`
* Generate make files with cmake: `$ cmake -G "MSYS Makefiles" ..` (because default on MSYS or MINGW is "NMake Makefiles")
* `$ make -j` (in MSYS2, the building can be several times slower than under Linux. `make -j` for parallel building will accelerate it).
* Test the examples like described in the Linux section.
* Install the gtk-?-fortran library into your MSYS2 directory (by default CMake uses `C:\Program Files (x86)` but the spaces will cause problems with pkg-config):
```bash
$ MSYS2_ARG_CONV_EXCL=- cmake . -G"MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=$MINGW_PREFIX
$ make -j install DESTDIR=/
```
That solution was found at https://stackoverflow.com/questions/44282788/cmake-msys2-wrong-install-path-for-library

See this [blog](https://mypvt.xyz/gtk-fortran/) if you want to use gtk-fortran and Code::Blocks in Windows.

## FreeBSD

`# pkg install git cmake pkgconf gcc11 gtk3`
(or `gtk4`)

After cloning the gtk-fortran directory:
```bash
$ cd gtk-fortran
$ mkdir build && cd build
$ cmake -D CMAKE_BUILD_TYPE=debug -D EXCLUDE_PLPLOT=true -D CMAKE_Fortran_COMPILER:FILEPATH="/usr/local/bin/gfortran11" ..
$ make
$ cd examples
$ ./gtkhello
```

The environment variable `LD_PRELOAD` is necessary if you have an error concerning `ligcc_s.so.1`:
```bash
$ export LD_PRELOAD=/usr/local/lib/gcc11/libgcc_s.so.1
```

FreeBSD lacks the `plplot-fortran` package. But you can install PLplot from source using CMake:
```bash
$ export FC=/usr/local/bin/gfortran11
$ cmake -D CMAKE_INSTALL_PREFIX=/home/osboxes/myPLplot ../plplot-5.15.0
$ make
$ sudo make install
```

and then build gtk-fortran:
```bash
$ PKG_CONFIG_PATH=/home/osboxes/myPLplot/lib/pkgconfig cmake -D CMAKE_BUILD_TYPE=debug ..
```

## macOS
Build gtk-fortran using the following steps (see https://github.com/vmagnin/gtk-fortran/issues/154) where you will adapt the `ln` command to you gcc version:
```bash
$ brew install gcc
$ ln -s /usr/local/Cellar/gcc@7/7.5.0/bin/gfortran-7 /usr/local/bin/gfortran
$ brew install gtk4
```
(or `gtk+3` for GTK 3)

Then you need to build plplot so that it has been built with the same version of gfortran. The `PLD_xcairo` setting needs to be off:
```bash
$ mkdir build && cd build
$ cmake -D PLD_xcairo=OFF ..
$ make
$ sudo make install
```

Now you can build gtk-fortran. You need to export the `pkg-config path`:
```bash
$ export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
$ mkdir build && cd build
$ cmake ..
$ make
$ sudo make install
```

You may also need:
```bash
$ export LIBRARY_PATH=/usr/local/lib/
```

If you have not installed PLplot, don't forget to use:
```
$ cmake -D EXCLUDE_PLPLOT=true ..
```

Search in the [Issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open+mac) tab to find messages from macOS users.

## Uninstalling gtk-fortran

It will generally be as easy as:
```bash
$ sudo make uninstall
```

Another solution is to remove by hand the files listed in `build/install_manifest.txt`

See https://gitlab.kitware.com/cmake/community/-/wikis/FAQ#can-i-do-make-uninstall-with-cmake
