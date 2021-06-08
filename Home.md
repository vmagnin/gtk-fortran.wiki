[[logo-gtk-fortran.png]]

[[Introduction|https://github.com/vmagnin/gtk-fortran/wiki#introduction]] | 
[[Quick start guide video|https://github.com/vmagnin/gtk-fortran/wiki#quick-start-guide-video]] | 
[[Citing gtk-fortran|https://github.com/vmagnin/gtk-fortran/wiki#citing-gtk-fortran]] | 
[[News|https://github.com/vmagnin/gtk-fortran/wiki#news]] | 
[[gtk-fortran architecture|https://github.com/vmagnin/gtk-fortran/wiki#gtk-fortran-architecture]] | 
[[Installation and building|https://github.com/vmagnin/gtk-fortran/wiki#installation-and-building]] | 
[[Tutorials|https://github.com/vmagnin/gtk-fortran/wiki#learning-gtk-fortran-programming]] | 
[[Roadmap|https://github.com/vmagnin/gtk-fortran/wiki#Roadmap]] |
[[Contributing|https://github.com/vmagnin/gtk-fortran/wiki#contributing-to-gtk-fortran]] | 
[[Licenses|https://github.com/vmagnin/gtk-fortran/wiki#licenses]]


# Introduction

The gtk-fortran project aims to offer scientists programming in Fortran a cross-platform library to build Graphical User Interfaces (GUI), licensed under GNU GPL 3 with the additional permissions described in the GCC Runtime Library Exception version 3.1. Gtk-fortran is a partial GTK / Fortran binding 100% written in Fortran, thanks to the ISO_C_BINDING intrinsic module for interoperability between C and Fortran. It offers interfaces to around 10000 GTK functions (GTK, GDK, GdkPixbuf, Cairo, Pango, GLib, GObject, GIO... and also GSK and graphene in GTK 4). Some hundreds have been used in our examples: see the list of [[Tested functions]] and the [[Status]] page for more informations.

Note that gtk-fortran goes beyond programming GUI:
* GTK includes the crossplatform GLib library which offers a lot of generic functions (regular expressions, hash, strings, hash tables, input/output...),
* and gtk-fortran offers also an interface to PLplot.

Although mainly developed under Linux, you can easily use it under Windows via MSYS2 or WSL. It runs also under UNIX systems like BSD, macOS and Raspbian on the Raspberry Pi.

You can join our small community to share knowledge, skills and code: just create a github account and you will be able to post messages and make pull requests. Every good will is welcome (see the [[How can I help ?|https://github.com/vmagnin/gtk-fortran/wiki#how-can-i-help-]] section at the end of the page).

## Quick start guide video
In this video, you will see how to install and build gtk-fortran and its examples in five minutes:
[![gtk-fortran video tutorial](https://github.com/vmagnin/gtk-fortran/blob/gtk3/screenshots/Screenshot_video_tutorial.png)](https://www.youtube.com/watch?v=2da95SDUs9I)

You will find some [[screenshots]] on the wiki and more in the screenshots directory. You can also watch this [short video under macOS](https://www.youtube.com/watch?v=eVtvsHUMhPs), or this [video under Windows](https://www.youtube.com/watch?v=WWY3SiVq3V8) posted by gtk-fortran users. You can also have a look at the list of [[Projects using gtk-fortran]].

## Citing gtk-fortran
gtk-fortran is entirely free (as in _free beer_ and _freedom_), but please acknowledge the use of gtk-fortran by citing the following publication:

Vincent MAGNIN, James TAPPIN, Jens HUNGER, Jerry DE LISLE, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109

[![DOI](http://joss.theoj.org/papers/10.21105/joss.01109/status.svg)](https://doi.org/10.21105/joss.01109)


# News
* 2021-06-03: a new repository https://github.com/vmagnin/gtk-fortran-extra offers more examples (under MIT license) demonstrating how you can obtain an application that can be built with or without its GUI.
* 2021-04-29: the main branch is now gtk4.
* 2021-04-28: **release of gtk-fortran 4.0** and gtk-fortran 3.24.28, respectively in the gtk4 and gtk3 branches. Starting with the 4.0 release, gtk-fortran will follow a classical semantic versioning: **gtk-fortran 4.0 is based on GTK 4.2 and GLib 2.68.** gtk-fortran 3.24.28 is based on GTK 3.24.28 and GLib 2.68.
* 2021-04-04: new [[How gtk-fortran is generated]] documentation page.
* 2021-04-04: [cairo-fortran](https://github.com/brocolis/cairo-fortran) is a derived project by Brocolis for people only interested in using the Cairo library.
* 2021-03-31: with the release of GTK 4.2.0, a brand new documentation site is available for GTK 4: https://docs.gtk.org/
* 2021-02-25: a new menubar.f90 example demonstrates a GTK 4 menubar based on GMenu and GAction. It also uses CSS styles.
* 2020-09-03: the video of our presentation at _FortranCon 2020_ is now online: [gtk-fortran: a GTK / Fortran binding](https://www.youtube.com/watch?v=G-3pJa081F0).
* 2020-07-22: a new [[Tutorials]] page was added with a first tutorial and all the resources to learn gtk-fortran programming.
* 2020-07-03: gtk-fortran has been presented at _FortranCon 2020_ (first International Conference targeting the development for and with the Fortran programming language): https://tcevents.chem.uzh.ch/event/12/contributions/52/
* 2020-05-26: added the `pixbuf_without_gui.f90` example which creates a PNG file without using any GTK window.


[[Older news]]

# gtk-fortran architecture

gtk-fortran is a three-stage rocket:
* its developers use the `src/cfwrapper/cfwrapper.py` script to parse the GTK `.h` header files and automatically generate the `src/*-auto.f90` files containing interfaces to the functions of the GTK libraries. See the [[How gtk-fortran is generated]] page for more details.
* The `src/gtk.f90` and the `src/*-auto.f90` files constitute the sources of the gtk-fortran interface. You can use all their functions to create your graphical user interface in your own program.
* But you can also decide to use the gtk_hl high level interface for gtk-fortran (`src/hl-*.f90` files) which offers a simplified interface to the most useful GTK functions.

The project offers also some tools, as the gtkf-sketcher, and many examples to help you learn and use gtk-fortran and GTK.


# Installation and building

## Git branches and tagged releases

The gtk3 branch is still maintained, although the main developments are now made on the gtk4 branch. The gtk2 branch is not maintained anymore.

To know which GTK and GLib versions were used to generate gtk-fortran, see the CHANGELOG.md file of that branch. If the GTK version on your system is older, you should have no problem because deprecated functions are removed only in the next major versions of GTK. But in GLib, deprecated functions are sometimes removed from one minor version to another, which can prevent building gtk-fortran on your machine. In that case, you can test an older tagged release by choosing one in the "Switch branches/tags" selection window. We create a new tagged release each time the `cfwrapper.py` script is used to wrap a new GTK version.

Note also that you can install on your system several gtk-fortran major versions, for example gtk-3-fortran and gtk-4-fortran.

## Dependencies
First, you need a Fortran compiler with the ISO_C_BINDING module (Fortran 2003) and some Fortran 2008 functions, for example gfortran which is mainly used to develop gtk-fortran. You also need the GTK development files and the CMake building system. 

If you want to build the PLplot examples, you need the PLplot development files and the PLplot Cairo driver. Note that the gtk3 branch needs PLplot>=5.13 and the gtk2 branch PLplot<=5.10. Note that if the PLplot package was not compiled with the Fortran compiler you use, the build will fail: for example, if you install the Ubuntu PLplot package (compiled with GCC), you can not build the PLplot examples with the Intel Fortran compiler. In that case, you will have to build PLplot from sources with the same compiler. The `.mod` files are compiler dependent.

## Downloading gtk-fortran
If you have a github account, you can simply clone the repository using git:

`$ git clone git@github.com:vmagnin/gtk-fortran.git`

else you can use git with https:

`$ git clone https://github.com/vmagnin/gtk-fortran.git`

or you can click in your browser on the _Code_ tab (top left), then click on the _Clone or download_ button on the right, then click on _Download ZIP_ and extract the files in your home directory.


## Linux
In a Debian based distribution like Ubuntu you need:
```bash
$ sudo apt install gfortran libgtk-3-dev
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

For parallel building use `make -j` or `make --jobs` (except in the gtk2 branch, where the build system was not yet parallelized).

If some examples cause a building error, you can ignore them with: `$ make -i`

CMake variables are set by using `-D <variable>=<value>`. For example to change the default install directory from `/usr/local` to `/usr`, type: `cmake -D CMAKE_INSTALL_DIR=/usr ..` And you can build in Debug mode using `-D CMAKE_BUILD_TYPE=debug`

Useful CMake variables that are specific to gtk-fortran are:
* `NO_BUILD_HL` Set this to disable building the High Level sub-library (includes PLplot and sketcher).
* `EXCLUDE_PLPLOT` Set this to disable building the PLplot integration even if PLplot is found.
* `INSTALL_EXAMPLES` Set this to install the source code of the examples into   `${CMAKE_INSTALL_DATAROOTDIR/gtk-fortran/examples<gtkversion>`, this would for example be useful if you were making a binary package of gtk-fortran.
* `NO_BUILD_EXAMPLES` Set this to prevent compiling the example programs, also mostly useful for packagers.

To interactively control the build, use `ccmake` in place of `cmake`.

Sometimes it can help to clean out the build directory with `$ make clean`. Remove also any `.mod` file that could lie around in the gtk-fortran subdirectories if you have compiled something without using CMake.

Note that you can also use `ninja` with CMake:
```bash
$ cmake -GNinja ..
$ ninja
```

CMake uses `f95`, which is generally a link toward the default Fortran compiler. You can override that, for example to choose a specific gfortran version or another compiler like `ifort`:
```bash
$ cmake -D CMAKE_Fortran_COMPILER:FILEPATH=$(which ifort) ..
```
Note that **you must use the same compiler to compile gtk-fortran and your own programs**, because the `.mod` files are compiler specific. And PLplot must also have been compiled with the same compiler (else use `-D EXCLUDE_PLPLOT=true`).

### Testing gtk-fortran

After building with CMake, you can use CTest to launch and test the examples from the `build` directory (with `-VV` to read all the outputs of the examples):

```bash
$ ctest -VV
``` 

Quickly testing that all examples launch can be done with the following options, to launch 4 examples simultaneously and close them after 3 seconds:

```bash
$ ctest --timeout 3 -j 4 -VV
```

Note that in that case, the tests are considered to have failed but it is because they are interrupted after 3 seconds.

You can use a regex to test only the matching examples, e.g. the pixbuf examples:

```bash
$ ctest -VV -j 4 -R pixbuf
```

You can use the `-I` option to launch a specific example, for example `ctest -I 10` to launch the 10th example, or `ctest -I ,,5` to launch one example over five.

You can also of course simply test gtk-fortran by running each example in the `build/examples` and `build/plplot` directories:

```bash
$ cd examples
$ ./gtkhello
```

### Compiling your own programs

On Linux and Unix systems the build system generates a pkg-config file and installs it. So building a single source file application should be as simple as:

    $ gfortran my_app.f90 $(pkg-config --cflags --libs gtk-3-fortran)

If you have made a default install to `/usr/local` you _may_ need to run:
    `export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`
(Or
    `setenv PKG_CONFIG_PATH /usr/local/lib/pkgconfig`
if you use csh or one of its derivatives). This will depend on your distribution, Ubuntu looks there by default, Pardus and Manjaro don't. With Fedora, you need `export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig/`.

If you use PLplot, don't forget to add its packages in the `pkg-config` command:

    $ gfortran my_plplot_app.f90 $(pkg-config --cflags --libs gtk-3-fortran plplot plplot-fortran)

## Windows
A first solution is to use WSL: in that [user post](https://github.com/vmagnin/gtk-fortran/issues/231), you will find some information on how to use gtk-fortran in a WSL2 Ubuntu installation and how to configure MS Visual Studio Code.

Another solution is to use MSYS2-MINGW64:
* Download, install and update as explained on the site [MSYS2](http://www.msys2.org/) (MSYS2 don't work anymore with Windows XP)
* Install the following packages via MSYS2-MSYS shell:
  * build tools: `$ pacman -S mingw-w64-x86_64-toolchain base-devel`
  * cmake and git: `$ pacman -S mingw-w64-x86_64-cmake git` (it will also install openssh and vim)
  * GTK and dependencies: `$ pacman -S mingw-w64-x86_64-gtk4` (or gtk3)
  * PLplot: `$ pacman -S mingw-w64-x86_64-plplot mingw-w64-x86_64-qhull mingw-w64-x86_64-libgd` (optional)
* Your MSYS2 directory size will be around 2 Gio.
* Start MSYS2-MINGW64 shell.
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
* Generate make files with cmake: `$ cmake -G "MSYS Makefiles" ..` (default on msys or mingw is "NMake Makefiles")
* `$ make -j` (in MSYS2, the building is several times slower than under Linux. `make -j` for parallel building will accelerate it).
* Launch the examples using command line: `$ cd examples` then `$ ./gtkhello` for example.
* Install the gtk-?-fortran library into your MSYS2 directory (by default CMake uses `C:\Program Files (x86)` but the spaces will cause problems with pkg-config):
```bash
$ MSYS2_ARG_CONV_EXCL=- cmake . -G"MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=$MINGW_PREFIX
$ make -j install DESTDIR=/
```
That solution was found at https://stackoverflow.com/questions/44282788/cmake-msys2-wrong-install-path-for-library

See this [blog](https://mypvt.xyz/gtk-fortran/) if you want to use gtk-fortran and Code::Blocks in Windows.

## FreeBSD

Tested in FreeBSD 12.1:
`# pkg install git cmake pkgconf gcc9 gtk3`

After cloning the gtk-fortran directory:
```bash
$ cd gtk-fortran
$ mkdir build && cd build
$ cmake -D CMAKE_BUILD_TYPE=debug -D EXCLUDE_PLPLOT=true -D CMAKE_Fortran_COMPILER:FILEPATH="/usr/local/bin/gfortran9" ..
$ make
$ cd examples
$ ./gtkhello
```
For parallel building use `make -j N` or `make --jobs N` where N is the number of jobs.

The environment variable `LD_PRELOAD` is necessary if you have an error concerning `ligcc_s.so.1`:
```bash
$ export LD_PRELOAD=/usr/local/lib/gcc8/libgcc_s.so.1
```

FreeBSD lacks the `plplot-fortran` package. But you can install PLplot from source using CMake:
```bash
$ export FC=/usr/local/bin/gfortran9
$ cmake -D CMAKE_INSTALL_PREFIX=/home/osboxes/myPLplot ../plplot-5.15.0
$ make
$ sudo make install
```

and then build gtk-fortran:
```bash
$ PKG_CONFIG_PATH=/home/osboxes/myPLplot/lib/pkgconfig cmake -D CMAKE_BUILD_TYPE=debug ..
```

## macOS
Build gtk-fortran using the following steps (see https://github.com/vmagnin/gtk-fortran/issues/154):
```bash
$ brew install gcc@7
$ ln -s /usr/local/Cellar/gcc@7/7.5.0/bin/gfortran-7 /usr/local/bin/gfortran
$ brew install gtk+3
```

Then you need to build plplot so that it has been built with the same version of gfortran. The `PLD_xcairo` setting needs to be off:
```bash
$ mkdir build && cd build
$ cmake .. -DPLD_xcairo=OFF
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

Search in the [Issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open+mac) tab to find messages from macOS users.

## Uninstalling gtk-fortran

It will generally be as easy as:
```bash
$ sudo make uninstall
```

Another solution is to remove by hand the files listed in `build/install_manifest.txt`

See https://gitlab.kitware.com/cmake/community/-/wikis/FAQ#can-i-do-make-uninstall-with-cmake


# Learning gtk-fortran programming

## Tutorials
In the [[Tutorials]] you will find many resources for learning gtk-fortran programming.

You may also be interested by the https://github.com/vmagnin/gtk-fortran-extra repository which offers more examples (under MIT license), especially demonstrating how you can obtain an application that can be built with or without its GUI.

## Which GTK functions can I use ?

The list of all the GTK functions available in gtk-fortran, with informations on the required files and the C prototype of the function, is in the `src/gtk-fortran-index.csv` file. It can happen that the function you need is not in gtk-fortran: you can post an issue and we will try to tune the `cfwrapper.py` to detect it, but in the meanwhile you can of course write your own Fortran / C interface for that function in your program.

Concerning the names of the modules you need, you can generally just look at the beginning of the names of the functions you use: `gtk_window_new` is in the `gtk` module, `cairo_curve_to` is in `cairo`... But all the enumerators of the libraries are placed in the `gtk` module, and also the functions `g_signal_connect*` which can not be wrapped by `cfwrapper.py` because they are defined by C macros using the `g_signal_connect_data` function.

## Advices to lower compilation time

gtk-fortran offering interfaces to around 10000 functions, you should add to your `use` statements the `only:` option to accelerate the compilation, e.g.:
```fortran
use gtk, only: gtk_init, gtk_window_new, GTK_WINDOW_TOPLEVEL, &
      & gtk_window_set_title, gtk_container_set_border_width, &
      & g_signal_connect, gtk_hbox_new, gtk_container_add, &
      & gtk_button_new_with_label, gtk_box_pack_start, &
      & gtk_widget_show, gtk_main, FALSE, CNULL, TRUE
```

To help you, the `usemodules.pl` perl script can scan your Fortran source files for GTK and related library functions and generate the required `use` statements. For more informations type:
``` bash
$ perl usemodules.pl --help
```

## Using Glade and gtkf-sketcher

The gtk-fortran code sketcher `gtkf-sketcher` aims to be a tool for [rapid application development (RAD)](http://en.wikipedia.org/wiki/Rapid_application_development) and is inspired by the Freebasic code sketcher [GTKtobac2](http://www.freebasic-portal.de/downloads/ressourcencompiler/gtktobac2-2-0-131.html). It can be used to generate/update Fortran source code for an existing Glade3 GUI-XML file via gtk-fortran to implement cross-platform GUI widgets.

The design of the GUI can be completely accomplished using the UI Designer [Glade3](http://glade.gnome.org/), where the GUI is saved as an GktBuilder XML-file. gtkf-sketcher can load and analyze this file and generates cross platform Fortran source code to show and handle the GUI-widgets.

This is a very basic manual for gtkf-sketcher:

- go into the `gtk-fortran/build/sketcher/` directory and run `./gtkf-sketcher`
- From its _File>Open_ menu, load the `example.glade` file available in the same directory (do not choose the `gtkf-sketcher.glade` which is the file used to build the GUI of gtkf-sketcher itself!).
- In the _Info_ tab, the content of the `example.glade` file is analyzed.
- Keep the default options available in the _Options_ tab and go directly to the _Output_ tab.
- Click on the _Write Files_ button.
- In the terminal, go inside the `gtk-fortran/build/sketcher/example` directory where gtkf-sketcher has generated the Fortran files of the example application.
- Compile and execute the example application: 
```bash
$ gfortran example.f90 -o example $(pkg-config --cflags --libs gtk-3-fortran)
$ ./example
```
You can then add code to manage each event of your GUI into the specified files.

# Roadmap

* 2021: improving the documentation and writing tutorials.
* 2021: updating the HL documentation for GTK 4.
* 2021: exploring what Object Oriented Programming Fortran features could bring in gtk-fortran.
* 2021: exploring the possibility of using coarrays parallel programming in a gtk-fortran application.
* gtk-fortran as an fpm package: see issue [[https://github.com/vmagnin/gtk-fortran/issues/229]].

# Contributing to gtk-fortran
* We need people building gtk-fortran under the more OS versions possible (particularly for Windows and macOS), for various architectures (32/64 bits, ARM...) and with various Fortran compilers (especially compilers other than gfortran and ifort). You can post the warnings or error messages obtained when building the project with `cmake -D CMAKE_BUILD_TYPE=debug ..` and running the examples.
* You can report issues and ask support in the [Issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open) tab.
* You can work on fixing [issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open) and make a Pull request.
* You can write new examples or improve existing examples and make a Pull request. Note that the GTK official C examples are available in the application gtk3-demo (`gtk-3-examples` Ubuntu package), and now gtk4-demo.
* Put a link on your site to <https://github.com/vmagnin/gtk-fortran/wiki>, and include the "GUI" and "graphical user interface" keywords to improve our pagerank in search engines. And cite gtk-fortran in your papers: [![DOI](http://joss.theoj.org/papers/10.21105/joss.01109/status.svg)](https://doi.org/10.21105/joss.01109)

# Licenses

* gtk-fortran is licensed under [GNU General Public License version 3](http://www.gnu.org/licenses/gpl.html), with the additional permissions described in the [GCC Runtime Library Exception version 3.1](https://www.gnu.org/licenses/gcc-exception-3.1.en.html).
* The wiki documentation is under the [GNU Free Documentation License 1.3](http://www.gnu.org/licenses/fdl.html). 
* The gtk-fortran logo uses the [GTK logo](http://commons.wikimedia.org/wiki/File:New_Gtk%2B.svg) (by Andreas Nilsson) and so is also under GNU Free Documentation License Version 1.2 or later & Creative Commons Attribution-Share Alike 3.0 Unported license. Its font is [DejaVu Sans](https://dejavu-fonts.github.io/), a font under a free license.
