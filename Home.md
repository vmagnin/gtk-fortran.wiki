[[logo-gtk-fortran.png]]

[[Introduction|https://github.com/vmagnin/gtk-fortran/wiki#introduction]] | 
[[Quick start guide video|https://github.com/vmagnin/gtk-fortran/wiki#quick-start-guide-video]] | 
[[Citing gtk-fortran|https://github.com/vmagnin/gtk-fortran/wiki#citing-gtk-fortran]] | 
[[News|https://github.com/vmagnin/gtk-fortran/wiki#news]] | 
[[gtk-fortran architecture|https://github.com/vmagnin/gtk-fortran/wiki#gtk-fortran-architecture]] | 
[[Installation and building|https://github.com/vmagnin/gtk-fortran/wiki#installation-and-building]] | 
[[Using gtk-fortran|https://github.com/vmagnin/gtk-fortran/wiki#using-gtk-fortran]] | 
[[Learning GTK|https://github.com/vmagnin/gtk-fortran/wiki#learning-gtk]] | 
[[How can I help ?|https://github.com/vmagnin/gtk-fortran/wiki#how-can-i-help-]] | 
[[History and Roadmap|https://github.com/vmagnin/gtk-fortran/wiki#history-and-roadmap]] | 
[[Tools used in this project|https://github.com/vmagnin/gtk-fortran/wiki#tools-used-in-this-project]] | 
[[Licenses|https://github.com/vmagnin/gtk-fortran/wiki#licenses]]


# Introduction

The gtk-fortran project aims to offer scientists programming in Fortran a cross-platform library to build Graphical User Interfaces (GUI), licensed under GNU GPL 3. Gtk-fortran is a partial GTK / Fortran binding 100% written in Fortran, thanks to the ISO_C_BINDING module for interoperability between C and Fortran, which is a part of the Fortran 2003 standard. It offers interfaces to around 10000 GTK functions (GTK, GDK, GdkPixbuf, Cairo, Pango, GLib, GObject, GIO...). Some hundreds have been used in our examples: see the list of [[Tested functions]] and the [[Status]] page for more informations.

Note that gtk-fortran goes beyond programming GUI:
* GTK includes the crossplatform GLib library which offers a lot of generic functions (regular expressions, random numbers, hash, strings, input/output...),
* and gtk-fortran offers also an interface to PLplot.

Although mainly developed under Linux, you can easily use it under Windows via MSYS2. It runs also under UNIX systems like BSD, macOS and Raspbian on the Raspberry Pi.

You can join our small community to share knowledge, skills and code: just create a github account and you will be able to post messages and make pull requests. Every good will is welcome (see the [[How can I help ?|https://github.com/vmagnin/gtk-fortran/wiki#how-can-i-help-]] section at the end of the page).

## Quick start guide video
In this video, you will see how to install and build gtk-fortran and its examples in five minutes:
[![gtk-fortran video tutorial](https://github.com/vmagnin/gtk-fortran/blob/gtk3/screenshots/Screenshot_video_tutorial.png)](https://www.youtube.com/watch?v=2da95SDUs9I)

You will find some [[screenshots]] on the wiki and more in the screenshots directory (especially in the gtk3 branch). You can also watch this [short video under MacOS](https://www.youtube.com/watch?v=eVtvsHUMhPs) posted by a gtk-fortran user. You can also have a look at the list of [[projects using gtk-fortran|https://github.com/vmagnin/gtk-fortran/wiki#some-projects-using-gtk-fortran]].

## Citing gtk-fortran
gtk-fortran is entirely free (as in _free beer_ and _freedom_), but please acknowledge the use of gtk-fortran by citing the following publication:

Vincent MAGNIN, James TAPPIN, Jens HUNGER, Jerry DE LISLE, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109

[![DOI](http://joss.theoj.org/papers/10.21105/joss.01109/status.svg)](https://doi.org/10.21105/joss.01109)


# News
* 2020-07-03: gtk-fortran has been presented at _FortranCon 2020_ (first International Conference targeting the development for and with the Fortran programming language): https://tcevents.chem.uzh.ch/event/12/contributions/52/
* 2020-06-22: work is in good progress in the gtk4 branch: it can now be built fully with CMake:
```bash
$ cmake -D CMAKE_BUILD_TYPE=debug ..
$ make -j
$ sudo make install
```
Nearly all the examples are now running with GTK 3.98.4 in Fedora 32, but some problems are still not fixed. See the overview here: https://github.com/vmagnin/gtk-fortran/issues/189
* 2020-05-26: added the `pixbuf_without_gui.f90` example which creates a PNG file without using any GTK window.
* 2020-05-07: **new gtk4 development branch.** The core of the library is ready to use. 
* 2020-05-07: **gtk-fortran 20.04 released** in the gtk3 branch based on GTK 3.24.18, GLib 2.64.2, generated under Lubuntu 20.04 x86_64. See the [CHANGELOG file](https://github.com/vmagnin/gtk-fortran/blob/gtk3/CHANGELOG.md) for more details.
* 2020-05-02: gtk-fortran is listed on the new "home of Fortran on the internet" (https://fortran-lang.org/).
* 2020-02-04: the "master" branch has been renamed "gtk2", and should not be used for new projets.
* 2019-05-30: Experimental and uncomplete `meson.build` files have been added. Meson>=0.53 is needed. Commands are `meson buildmeson` and `ninja -C buildmeson`. The gtk-fortran library can be inst	alled using `sudo ninja -C buildmeson install`, but there is still some problems for installing the `.mod` files (see https://github.com/mesonbuild/meson/issues/5374). **Please use CMake for production !**


[[Older news]]

# gtk-fortran architecture

gtk-fortran is a three-stage rocket:
* its developers use the `src/cfwrapper.py` script to parse the GTK `.h` header files and automatically generate the `src/*-auto.f90` files containing interfaces to the functions of the GTK libraries. Normally, you should not use `cfwrapper.py` except if you know what you do.
* The `src/gtk.f90` and the `src/*-auto.f90` files constitute the sources of the gtk-fortran interface. You can use all their functions to create your graphical user interface in your own program.
* But you can also decide to use the gtk_hl high level interface for gtk-fortran (`src/hl-*.f90` files) which offers a simplified interface to the most useful GTK functions.

The project offers also some tools, as the gtkf-sketcher, and many examples to help you learn and use gtk-fortran and GTK.


# Installation and building

## Git branches and tagged releases

The current and stable branch is for GTK 3. If you are already familiar with GTK, you can already play with the GTK 4 branch that is actively developed (GTK 4.0 could be released at Fall 2020).

To know which GTK and GLib versions were used to generate gtk-fortran, see the CHANGELOG.md file of that branch. If the GTK version on your system is older, you should have no problem because deprecated functions are removed only in the next major versions of GTK. But in GLib, deprecated functions are sometimes removed from one minor version to another, which can prevent building gtk-fortran on your machine. In that case, you can test an older tagged release by choosing one in the "Switch branches/tags" selection window. We create a new tagged release each time the `cfwrapper.py` script is used to wrap a new GTK version.

Note also that you can install on your system several gtk-fortran branches, for example gtk-3-fortran and gtk-4-fortran.

## Dependencies
First, you need a Fortran compiler with the ISO_C_BINDING module (Fortran 2003) and some Fortran 2008 functions, for example gfortran which is mainly used to develop gtk-fortran. You also need the GTK development files and the CMake building system. 

If you want to build the PLplot examples, you need the PLplot development files and the PLplot Cairo driver. Note that the gtk3 branch needs PLplot>=5.13 and the gtk2 branch PLplot<=5.10.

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

For parallel building use `make -j` or `make --jobs`.

If some examples causes a building error, you can ignore them with: `make -i`

CMake variables are set by using `-D <variable>=<value>`. For example to change the default install directory from `/usr/local` to `/usr`: `cmake -D CMAKE_INSTALL_DIR=/usr ..` And you can build in Debug mode using `-D CMAKE_BUILD_TYPE=debug`

Useful CMake variables that are specific to gtk-fortran are:
* `NO_BUILD_HL` Set this to disable building the High Level sub-library (includes PLplot and sketcher).
* `EXCLUDE_PLPLOT` Set this to disable building the PLplot integration even if PLplot is found.
* `INSTALL_EXAMPLES` Set this to install the source code of the examples into   `${CMAKE_INSTALL_DATAROOTDIR/gtk-fortran/examples<gtkversion>`, this would for example be useful if you were making a binary package of gtk-fortran.
* `NO_BUILD_EXAMPLES` Set this to prevent compiling the example programs, also mostly useful for packagers.

To interactively control the build, use 'ccmake' in place of 'cmake'.

Sometimes it can help to clean out the build directory with `$ make clean`. Remove also any `.mod` file that could lie around in the gtk-fortran subdirectories if you have compiled something without using CMake.

Note that you can also use `ninja` with CMake:
```bash
$ cmake -GNinja ..
$ ninja
```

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

### Alternative to CMake

If you really do not want to install CMake, you can alternatively use the `src/alt_build_test.sh` bash script to compile and run all the gtk-fortran files and all examples, using gfortran by default (to use another compiler, use the following syntax: `GFC='mycompiler' ./alt_build_test.sh`). This script was tested in Ubuntu, but you may have to adapt it to your distribution.

And if you know which gtk-fortran files are needed, you can also simply compile and run each example as follow, from the `src/ directory`:
```bash
$ gfortran glib-auto.f90 cairo-auto.f90 gdk-auto.f90 gdk-pixbuf-auto.f90 gtk.f90 ../examples/julia_pixbuf.f90 `pkg-config --cflags --libs gtk+-3.0`
$ ./a.out
```

## Windows
The easiest way is to use MSYS2-MINGW64 and CMake:
* Download, install and update as explained on the site [MSYS2](http://www.msys2.org/) (MSYS2 don't work anymore with Windows XP)
* Install the following packages via MSYS2-MSYS shell:
  * build tools: `$ pacman -S mingw-w64-x86_64-toolchain base-devel`
  * cmake and git: `$ pacman -S mingw-w64-x86_64-cmake git` (it will also install openssh and vim)
  * GTK 3 and dependencies: `$ pacman -S mingw-w64-x86_64-gtk3`
  * PLplot: `$ pacman -S mingw-w64-x86_64-plplot mingw-w64-x86_64-qhull mingw-w64-x86_64-libgd` (optional)
* Your MSYS2 directory size will be around 2 Gio.
* Start MSYS2-MINGW64 shell.
* Install gtk-fortran either by downloading and extracting the .tar.gz:
  * `$ wget https://github.com/vmagnin/gtk-fortran/archive/gtk3.tar.gz`
  * `$ tar -xvzf gtk3.tar.gz`
* Either using git:
  * `$ mkdir .ssh`
  * Copy your key `id_rsa` in the `.ssh` directory.
  * `$ git clone git@github.com:vmagnin/gtk-fortran.git`
* `$ cd gtk-fortran-gtk3`
* `$ mkdir build && cd build`
* Generate make files with cmake: `$ cmake -G "MSYS Makefiles" ..` (default on msys or mingw is "NMake Makefiles")
* `$ make -j` (in MSYS2, the building is several times slower than under Linux. `make -j` for parallel building will accelerate it).
* Launch the examples using command line: `$ cd examples` then `$ ./gtkhello` for example.
* Install the gtk-?-fortran library into your MSYS2 directory (by default CMake uses C:\Program Files (x86) but the spaces will cause problems with pkg-config):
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
brew install gcc@7
ln -s /usr/local/Cellar/gcc@7/7.5.0/bin/gfortran-7 /usr/local/bin/gfortran
brew install gtk+3
```

Then you need to build plplot so that it has been built with the same version of gfortran. The PLD_xcairo setting needs to be off:
```bash
mkdir build && cd build
cmake .. -DPLD_xcairo=OFF
make
sudo make install
```

Now you can build gtk-fortran. You need to export the `pkg-config path`:
```bash
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
mkdir build && cd build
cmake ..
make
sudo make install
```

Search in the [Issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open+mac) tab to find messages from macOS users.

## Uninstalling gtk-fortran

It will generally be as easy as:
```bash
sudo make uninstall
```

Another solution is to remove by hand the files listed in `build/install_manifest.txt`

See https://gitlab.kitware.com/cmake/community/-/wikis/FAQ#can-i-do-make-uninstall-with-cmake


# Using gtk-fortran

## Which GTK functions can I use ?

The list of all the functions available in gtk-fortran, with informations on the required files and the C prototype of the function, is in the `src/gtk-fortran-index.csv` file. It can happen that the function you need is not in gtk-fortran: you can post an issue and we will try to tune the `cfwrapper.py` to detect it, but in the meanwhile you can of course write your own Fortran / C interface for that function in your program.

Concerning the names of the modules you need, you can generally just look at the beginning of the names of the functions you use: `gtk_window_new` is in the `gtk` module, `cairo_curve_to` is in `cairo`... But all the enumerators of the libraries are placed in the `gtk` module, and also the functions `g_signal_connect*` which can not be wrapped by `cfwrapper.py` because they are defined by C macros using the `g_signal_connect_data` function.

## Building your own GTK application

On Linux and Unix systems the build system generates a pkg-config file and installs it. So building a single source file application should be as simple as:

    gfortran my_app.f90 $(pkg-config --cflags --libs gtk-3-fortran)

If you have made a default install to `/usr/local` you _may_ need to run:
    `export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`
(Or
    `setenv PKG_CONFIG_PATH /usr/local/lib/pkgconfig`
if you use csh or one of its derivatives). This will depend on your distribution, Ubuntu looks there by default, Pardus and Manjaro don't. With Fedora, you need `export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig/`.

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
perl usemodules.pl --help
```

## Using Glade and gtkf-sketcher

The gtk-fortran code sketcher gtkf-sketcher aims to be a tool for [rapid application development (RAD)](http://en.wikipedia.org/wiki/Rapid_application_development) and is inspired by the Freebasic code sketcher [GTKtobac2](http://www.freebasic-portal.de/downloads/ressourcencompiler/gtktobac2-2-0-131.html). It can be used to generate/update Fortran source code for an existing Glade3 GUI-XML file via the GTK / Fortran binding gtk-fortran to implement cross-platform GUI widgets.

The design of the GUI can be completely accomplished using the UI Designer [Glade3](http://glade.gnome.org/), where the GUI is saved as an GktBuilder XML-file. gtkf-sketcher can load and analyze this file and generates cross platform Fortran source code to show and handle the GUI-widgets.

## Known issues or limitations
Parsing more than 750 `.h` header files is not an easy task. So gtk-fortran can not implement 100% of GTK functions and constants and have some limitations:
* Around 135 functions with optional arguments ([variadic fuctions](http://en.wikipedia.org/wiki/Stdarg.h)) are not implemented. But these functions are often also available with an array argument to solve binding problems (for example `gtk_list_store_new` / `gtk_list_store_newv`). See [http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs](http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs)
* Very few GTK types are not yet implemented.
* Macro functions and constants (`#define`) are not implemented. 
* Structures (`struct`) are not implemented.
* Some enums are excluded by cfwrapper.py: "GSocketFamily", "GSocketMsgFlags", "GdkPixdataType", "GIOCondition", "GDBusInterfaceSkeletonFlags", "GdkSeatCapabilities", "GdkAxisFlags".
* Fortran has no unsigned integers, so problems could occur if you pass great values between Fortran and GTK. See the `tests.f90` file.

See also the list of [opened issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open).


# Learning GTK

You can begin by studying the examples available in the `examples/` directory (gtk3 branch), beginning by [gtkzero_gapp.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/gtkzero_gapp.f90) (just creates an empty GTK window) and [gtkhello.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/gtkhello.f90) (a window with two buttons). Those simple examples are heavily commented in order to help you learn the GTK basics.

Note that in GTK 4, the recommended way to write a GTK program is using GtkApplication like in the gtkzero_gapp.f90 example: in the gtk3 branch, it's the only example using GtkApplication. Try to follow this example for your own programs in order to ease the porting to GTK 4.

If you want to draw progressively a picture pixel by pixel during a scientific computation, [mandelbrot_pixbuf.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/mandelbrot_pixbuf.f90) is a good starting point. You can even simply create a PNG file without creating any GUI, by using the GdkPixbuf library: see [pixbuf_without_gui.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/pixbuf_without_gui.f90).

To understand the GTK event-driven programming model, read the [Main loop and Events](https://developer.gnome.org/gtk3/stable/gtk3-General.html) documentation page. Concerning designing a GUI, see [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/stable/).

You also need to have some knowledge about the Fortran 2003 ISO_C_BINDING module. The first of these link is a good short introduction to this subject:
* John Reid, [Interoperability with C](http://www.fortran.bcs.org/2002/interop.htm), an introduction to ISO_C_BINDING.
* John Reid, [The New Features of Fortran 2003](https://wg5-fortran.org/N1601-N1650/N1648.pdf).
* [Fortran 2008 Standard Draft (WD 1539-1)](http://www.j3-fortran.org/doc/year/10/10-007.pdf)
* Richard J. Hanson, Tim Hopkins, _Numerical Computing with Modern Fortran._ Philadelphia: SIAM, 2013, ISBN 978-1-611973-11-2
* Arjen Markus, _Modern Fortran in Practice._ 1st ed. Cambridge: Cambridge University Press, 2012. http://dx.doi.org/10.1017/CBO9781139084796.
* Michael Metcalf, John Reid, Malcolm Cohen, _fortran 95/2003 explained._ Oxford: Oxford University Press, 2004, ISBN 978-0-19-852693-3.

Some good blogs to learn GTK:
* The awesome [Michael B. YouTube channel](https://www.youtube.com/channel/UCeZXCNsTodx0EPcAfc6s0Ew/playlists) offers more than two hundreds video tutorials on GTK 3 !
* [GtkDcoding - Musings of a GtkD Coder](https://gtkdcoding.com/)
* [GTK Glade C Programming Tutorial](https://prognotes.net/gtk-glade-c-programming/)

The following books are a good source to learn GTK. The first one is about GTK 2, the second one GTK 3:
* Andrew Krause, [Foundations of GTK+ Development](http://www.apress.com/9781590597934), _Apress_, 2007, ISBN-13: 978-1-59059-793-4, 630pp, $36.99 (eBook). You can download the C examples [here](http://www.apress.com/downloadable/download/sample/sample_id/537/). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=HG445pffavYC&printsec=frontcover&hl=fr#v=onepage&q&f=false).
* David Ashley, Andrew Krause, [Foundations of PyGTK Development - GUI Creation with Python](https://www.apress.com/gp/book/9781484241783), _Apress_, 2019, ISBN-13: 978-1-4842-4178-3, 563pp, $34.31. You can download the Python examples [here](https://github.com/Apress/foundations-of-pygtk-development). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=_QyBDwAAQBAJ&printsec=frontcover&dq=Foundations+of+PyGTK+Development&hl=fr&sa=X&ved=0ahUKEwiUrfzandHnAhVIz4UKHY3uBMUQ6AEIKTAA).

## Some external docs about gtk-fortran:
* [Fortran Tools - Chapter 16: GTK](http://www.fortran.com/Fortran_Tools.pdf): this document edited by _The Fortran Company_ contains a chapter about programming GTK GUIs using the gtk-fortran High Level interface and shows how to use Glade & GTKBuilder to design a GUI.
* [How to use GTK-Fortran with Code::Blocks IDE](http://cbfortran.sourceforge.net/gtk-fortran/)

## Some useful links:
* [The GTK Project](http://www.gtk.org/)
    * GTK 3: 
        * [Getting Started with GTK+](https://developer.gnome.org/gtk3/stable/gtk-getting-started.html)
        * [Migrating from previous versions of GTK](http://developer.gnome.org/gtk3/stable/migrating.html)
        * [GTK 3 Reference Manual](http://developer.gnome.org/gtk3/stable/)
* Drawing with GTK:
    * [Cairo documentation](http://cairographics.org/documentation/)
    * [The Cairo graphics tutorial](http://zetcode.com/tutorials/cairographicstutorial/) in C language.
    * [Gdk-pixbuf](http://openbooks.sourceforge.net/books/wga/graphics-gdk-pixbuf.html)
* [The official GTK Discourse Forum](https://discourse.gnome.org/c/platform/).
* [The GTK official blog](https://blog.gtk.org/).
* [A french GTK forum (developpez.com)](http://www.developpez.net/forums/f377/general-developpement/programmation-linux/gtk/gtkp/)


# How can I help ?
* You can report issues and ask support in the [Issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open) tab.
* You can work on fixing [issues](https://github.com/vmagnin/gtk-fortran/issues?sort=created&direction=desc&state=open) and make a Pull request.
* You can write new examples or improve existing examples and make a Pull request. Note that the GTK official C examples are available in the application gtk3-demo (`gtk-3-examples` Ubuntu package).
* We need people building gtk-fortran under the more OS versions possible (particularly for Windows and macOS), for various architectures (32/64 bits, ARM...) and with various Fortran compilers. You can post the warnings or error messages obtained when building with `cmake -D CMAKE_BUILD_TYPE=debug ..`
* Put a link on your site to <https://github.com/vmagnin/gtk-fortran/wiki>, and include the "GUI" and "graphical user interface" keywords to improve our pagerank in search engines. And cite gtk-fortran in your papers: [![DOI](http://joss.theoj.org/papers/10.21105/joss.01109/status.svg)](https://doi.org/10.21105/joss.01109)


# History and Roadmap

## History
This project is based on [Tobias Burnus' post on comp.lang.fortran](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/8e1f7777544fb580/49403d9bdbef53f9?q=#49403d9bdbef53f9
) newsgroup (2nd May 2007 13:10) where he gave an example of a Fortran 2003 program creating a minimalist GUI (an empty GTK window) using ISO_C_BINDING. Vincent Magnin posted a [message on the 27th December 2010](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/0024328717f38eb9) and got into contact with Jerry DeLisle on the 29th. They launched together the project in January 2011. Other contributors then joined: James Tappin, Jens Hunger...

Gtk-fortran is referenced in the following books: 
* Markus, Arjen. _Modern Fortran in Practice._ 1st ed. Cambridge: Cambridge University Press, 2012, http://dx.doi.org/10.1017/CBO9781139084796.
* Curcic, Milan. [_Modern Fortran - Building efficient parallel applications._](https://www.manning.com/books/modern-fortran) Manning Publications, Manning Early Access Program (MEAP), May 2020 (estimated), ISBN 9781617295287.

A paper was published in the  _Journal of Open Source Software_ in 2019.

## Roadmap
* 2020: working on the GTK 4 migration (see issue [[https://github.com/vmagnin/gtk-fortran/issues/101]]).

## Some projects using gtk-fortran
* "The VCU nuclear reactor simulator, [Richmond Pile 3](https://egr.vcu.edu/departments/mechanical/research/nuclear-simulator-lab/), is a classroom and research tool that emulates a large commercial pressurized water reactor (PWR)." Tincher, D. and Bilbao y León, S. and Miller, J., "Progress on real-time, interactive modeling and simulation of nuclear power plants", _17th International Topical Meeting on Nuclear Reactor Thermal Hydraulics,_ NURETH 2017, September 2017.
* [UncertRadio 2](https://www.thuenen.de/de/fi/arbeitsbereiche/meeresumwelt/leitstelle-umweltradioaktivitaet-in-fisch/uncertradio/). Kanisch G., "Generalized evaluation of environmental radioactivity measurements with UncertRadio. Part I: Methods without linear unfolding"
(2016) _Applied Radiation and Isotopes,_ 110, pp. 28-41,  http://dx.doi.org/10.1016/j.apradiso.2015.12.003.
* [NetworkMaker Editor](http://www.biocenter.helsinki.fi/salazar/NetworkMaker_Users_manual.pdf).
* [gPowDi](https://redmine.dorde.de/projects/gpcell): Powder Diffraction GUI.
* [RPN Scientific calculator](https://github.com/jtappin/RPNcalc/wiki)
* [GRAFFER](https://github.com/jtappin/graffer/wiki)
* [Simply Fortran](http://packages.simplyfortran.com/search/index.html) offers some gtk-fortran packages on their package server.


# Tools used in this project
* [GTK](http://www.gtk.org/) of course...
* [GNU Fortran (gfortran)](http://gcc.gnu.org/fortran/).
* Scripting languages: [Python](http://www.python.org/), [Perl](http://www.perl.org/), [GNU Bash](https://www.gnu.org/software/bash/).
    * To test [regular expressions](http://en.wikipedia.org/wiki/Regular_expression): [regexxer](http://regexxer.sourceforge.net/). See also the [Pythex](https://pythex.org/) online Python regular expression editor.
    * Code checkers: [Pylint](https://www.pylint.org/), [ShellCheck](https://www.shellcheck.net/).
* [git](http://git-scm.com/), the fast version control system.
    * Scott Chacon, [Pro Git](https://git-scm.com/book/en/v2), APress, 2009, a Creative Commons book.
* [CMake](http://www.cmake.org/), the cross-platform, open-source build system.
    * Ken Martin, Bill Hoffm, [Mastering CMake - A Cross-Platform Build System](https://www.kitware.com/what-we-offer/#books). Kitware, 2010, ISBN 978-1930934313.
* [GNU Make](https://www.gnu.org/software/make/manual/make.html), [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/).
* [PLplot](http://plplot.sourceforge.net/).
* [VirtualBox](https://www.virtualbox.org/) with [OSBoxes](https://www.osboxes.org/) virtual machines. 
* [Linux Ubuntu](http://www.ubuntulinux.org/), [Debian](http://www.debian.org/), [Fedora](http://fedoraproject.org/), [Arch Linux](https://www.archlinux.org/), [Pardus](http://www.pardus.org.tr/), [FreeBSD](https://www.freebsd.org/)...
* [MSYS2](http://www.msys2.org/) and Windows.
* [Meld](http://meld.sourceforge.net/): a visual diff and merge tool.
* [Scrot](https://en.wikipedia.org/wiki/Scrot): a command line screen capturing tool.
* The video tutorial was made using [recordMyDesktop](http://recordmydesktop.sourceforge.net/about.php), [Kdenlive](https://kdenlive.org/) and [eSpeak NG](https://github.com/espeak-ng/espeak-ng) with a [MBROLA](http://espeak.sourceforge.net/mbrola.html) voice.


# Licenses
Gtk-fortran is licensed under [GNU General Public License version 3](http://www.gnu.org/licenses/gpl.html). The wiki documentation is under the [GNU Free Documentation License 1.3](http://www.gnu.org/licenses/fdl.html). The gtk-fortran logo uses the [GTK logo](http://commons.wikimedia.org/wiki/File:New_Gtk%2B.svg) (by Andreas Nilsson) and so is also under GNU Free Documentation License Version 1.2 or later & Creative Commons Attribution-Share Alike 3.0 Unported license. Its font is [DejaVu Sans](https://dejavu-fonts.github.io/), a font under a free license.
