[[logo-gtk-fortran.png]]

The gtk-fortran project aims to offer scientists programming in Fortran a cross-platform library to build Graphical User Interfaces (GUI). Gtk-fortran is a partial GTK+ / Fortran binding 100% written in Fortran, thanks to the ISO_C_BINDING module for interoperability between C and Fortran, which is a part of the Fortran 2003 standard. GTK+ is a free software cross-platform graphical library available for Linux, Unix, Windows and Mac OS X. 
 
gtk-fortran offers currently an interface to more than 8700 GTK+ 2 and GTK+ 3 functions (GTK, GDK, GdkPixbuf, Cairo, Pango, ATK, GLib, GObject, GIO). These interfaces were automatically created by a python script which parses the C header files of the GTK+ libraries. gtk-fortran has already been tested under Linux, Mac OS X, Windows 7, on 32 bits and 64 bits machines, and on Big-endian and Little-endian machines. See the list of [[Tested functions]] and the [[Status]] page for more informations. gtk-fortran is distributed under [GNU GPL 3 license](http://www.gnu.org/licenses/gpl.html). The wiki documentation is under the [GNU Free Documentation License 1.3](http://www.gnu.org/licenses/fdl.html).


The second phase of the project is now concentrating on testing and writing examples. You can join our small community to share knowledge, skills and code: just create a github account and you will be able to post messages. Every good will is welcome.

[[julia_pixbuf-ubuntu_11_04_32bits.png|frame|alt=julia_pixbuf.f90 example with gtk-fortran on Ubuntu 11.04]]

More [[Screenshots]].

# News
* 22-01-2013: Arch PKGBUILDs submitted to the [AUR](https://aur.archlinux.org/) for Arch and Arch-derived distros. Packages are `gtk-2-fortran-git` and `gtk-3-fortran-git`.
* 08-19-2012: Reorganize branches such that:
 * master is for gtk+2.24 and glib 2.32 (Ubuntu Precise)
 * gtk3 is for gtk+3.4 and glib 2.32 (Ubuntu Precise)
 * gtk2-old is for gtk+2.24 and glib 2.28.
 * gtk3-old is for gtk+3.2 and glib 2.30.
* 08-10-2012: Plplot integration with gtk-fortran is now automatically built by the `cmake` build system if plplot libraries and module files are found on the system, a tutorial on using plplot and gtk-fortran is under construction. [[Plplot integration]]
* 07-28-2012: a new branch gtk2_24_glib2_32 has been created (deprecated functions have been deleted in GLib 2.32). gtk-fortran has been compiled and tested with Ubuntu 12.04 which is coming with gfortran 4.6.3, GTK+ 2.24.10 and GLib 2.32.3. The GTK+ 3.4.2 version is now under testing in the test branch.
* 07-24-2012: [PLplot](http://plplot.sourceforge.net/) functionalities have been added to gtk-fortran ! (see the graphics/plplot directory).
* 05-18-2012: NULL, CNULL, FNULL parameters replaced by the corresponding iso_c_binding names (c_null_ptr...) in all the files of the project (master and gtk3 branch).
* 10-12-2011: gtk-fortran has been compiled and tested with Ubuntu 11.10 which is coming with gfortran 4.6.1, GTK+ 2.24.6 and GTK+ 3.2.0. The repository has been updated.
* 06-03-2011: jtappin's [RPN Scientific calculator](https://github.com/jtappin/RPNcalc) is a good example of what can be done with gtk-fortran.
* 05-19-2011: Added first version of the [[GTK+ Fortran code sketcher]] gtkf-sketcher.
* 05-07-2011: Added tree widget and also table and notebook containers to `gtk-hl.f90`.
* 04-24-2011: Added multi column list to `gtk-hl.f90`, also demo in `examples/hl-list_n.f90`.
* 04-19-2011: Added Wiki page documenting `gtk-sup.f90` [[Supplementary routines]]
* 04-19-2011: gtk-fortran is now listed on the [GTK+ Language Bindings](http://www.gtk.org/language-bindings.php) page.

[[Older news]]

# Installation
First, you need a Fortran compiler with the ISO_C_BINDING module. If your compiler is compliant with the Fortran 2003 standard, this module should be present. Else you can download gfortran, a free software compiler (see the links at the bottom of this page).

To download all the project files, click on _Source_ (top left), then just below _Switch branches_ to "master" if you use GTK+ 2 or "gtk3" for GTK+ 3, then click on the _Downloads_ button on the right, then choose the .tar.gz or .zip archive depending on your system. The only files you absolutely need are gtk.f90 and the *-auto.f90 files. You can copy them in the same directory as your program or in a specific directory.

gtk-sup.f90 and gtk-hl.f90 are needed for list_demo.f90 and the hl-*.f90 files (see  [[gtk_hl:-A-high-level-interface-for-Gtk-Fortran]]).

The usemodules.py python script can be useful to find which GTK+ functions are used in your programs (see advices to lower compilation time). Python scripts have been tested under Linux with python 2.6.6 and 2.7.2.

## Linux
If you use the GNU Fortran compiler, you need gfortran 4.6 or higher. Recent distributions like Fedora 15 and Ubuntu 11.10 come with it. You also need to install the GTK+ development files (Ubuntu example):
```bash
sudo apt-get install gfortran libgtk2.0-dev libgtk-3-dev
```

If your distribution comes with a lower gfortran version, you can [download the install file](http://gfortran.org/download/i686/) or [the 64-bit version](http://gfortran.com/download/x86_64/), 
and install it by typing something like:
```bash
sudo tar -xzvf gfortran-4.6-20110107-linux-i686.tar.gz -C / 
```

The path to the compiler is then ```/usr/local/bin/gfortran```

Notes:

* depending on your installation, you may also need the packages libmpc2 and libmpfr1ldbl.
* gtk-fortran has also been tested with the compilers:
    * Intel Fortran 12.0.0 on x86-ubuntu-maverick (bdsatish, 02-14-2011).
    * g95 version 0.93, Ubuntu x86_64 (bonanza, 02-17-2011).
    * g95 (2010-06-16 debian version), Ubuntu 10.10, 32 bits (vmagnin).


## Windows
All the examples were tested under Windows 7 (32 bits) using gfortran 4.6.0 20110115 (experimental) and the dll of GTK+ 2.22.1, put in the src directory. You can use the test.bat batch file.

You can download the all-in-one GTK+ 2.22 bundle at [[http://www.gtk.org/download/win32.php]]. More recent versions of some individual libraries (GTK+ 2.24) can be found at [[http://ftp.gnome.org/pub/gnome/binaries/win32/gtk+/]].

Note that for high-level examples you need GTK+ 2.18 or higher, and 2.24 for gtkbuilder2.f90 and julia_pixbuf.f90.

## Mac OS X
The examples were tested under Mac OS X 10.6.7 (Darwin 10.7.0 on x86_64), with the quartz version of GTK2. gtk2 and gfortran 4.6 were built using macports. 


# Compilation
## Linux
See the test.sh bash script to compile all the library and all examples using gfortran (test95.sh for g95).

## Windows
See the test.bat script to compile all the library and all examples.

## Advices to lower compilation time
Concerning the names of the modules you need, you can generally just look at the beginning of the names of the functions you use: gtk_window_new is in the gtk module, cairo_curve_to is in cairo... Note that all enumerators are currently in the gtk module.

gtk-fortran modules offering interfaces to more than 8000 functions, you should add to your USE statements the ONLY option, e.g.:
```
use gtk, only: gtk_init, gtk_window_new, GTK_WINDOW_TOPLEVEL, gtk_window_set_title, &
      & gtk_container_set_border_width, g_signal_connect, gtk_hbox_new, gtk_container_add, &
      & gtk_button_new_with_label, gtk_box_pack_start, gtk_widget_show, gtk_main, FALSE, &
      & CNULL, TRUE
```

The compilation time will be ten times faster than with a simple "use gtk" statement ! To help you, the usemodules.py script can analyze your programs and generate the usemodules.txt file with the USE statements you need. Simply type for example:
``` bash
python usemodules.py ../examples
```
But the script does not find all used symbols and you will generally need to complete the USE statements by hand.
Note also that the compilation time with gfortran under Windows is ten times longer than under Linux (why ?)


# Known issues or limitations
* Very few GTK+ types are not yet implemented.
* Macro functions (#define) are not implemented. 
* Structures (struct) are not implemented.
* gstdio.h and giochannel.h were excluded because some functions are declared twice (UNIX and non UNIX systems for example).
* 85 functions with optional arguments ([variadic fuctions](http://en.wikipedia.org/wiki/Stdarg.h)) are not implemented. Some of these functions are also available with an array argument to solve binding problems (for example gtk_list_store_new / gtk_list_store_newv), but not all. See [http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs](http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs)
* Some enums are still missing, like GdkPixdataType.
* All enums are in the gtk module. It would be better either to dispatch them in the right modules or to create an enums module.
* g_signal_connect: should have been be declared as a function returning a c_long (handler_id).
* Fortran has no unsigned integers, so problems could occur if you pass great values between Fortran and GTK+. See the tests.f90 file.
* Missing deallocate in gtk_init() ? (g95 message when the program is quited).

See also the [Issues](https://github.com/jerryd/gtk-fortran/issues?sort=created&direction=desc&state=open) page.

# Roadmap
* The first phase (proof concept) is over.
* Second phase: writing more examples to test a maximum of widgets, with GTK+ 2 & 3.
* Future: 
    * Planning a 0.1 release ?
    * Adding some plotting capabilities (see https://github.com/jerryd/gtk-fortran/issues/25).
    * We could use the [GObject Introspection project](http://live.gnome.org/GObjectIntrospection). See https://github.com/jerryd/gtk-fortran/issues/27.

# How can I help ?
* We need people compiling and running the examples under various OS, architectures (32/64 bits...) and with various Fortran compilers. You can signal bugs.
* You can write new examples or improve existing examples and share them with the community. Note that C examples are available in the applications gtk-demo and gtk3-demo (`gtk-3-examples` and `gtk2.0-examples` Ubuntu packages).
* If you have knowledge about GIR format or XML parsing with python, your help can be precious for future versions.
* You can simply talk to your colleagues of this new possibility of creating Graphical User Interfaces for their Fortran programs.
* Put a link on your site to <https://github.com/jerryd/gtk-fortran/wiki>, and include the "gui" and "graphical user interface" keywords. It will improve the pagerank of the project in search engines.

# History
This project is based on [Tobias Burnus' post on comp.lang.fortran](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/8e1f7777544fb580/49403d9bdbef53f9?q=#49403d9bdbef53f9
) newsgroup (2nd May 2007 13:10) where he gave a little example of a Fortran 2003 program creating a minimalist GUI (an empty GTK window !) using ISO_C_BINDING. Vincent Magnin posted a [message on the 27th December 2010](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/0024328717f38eb9) and got into contact with Jerry DeLisle on the 29th. They launched together the project in January 2011. Other contributors then joined: James Tappin, Jens Hunger...


# License
Gtk-fortran is licensed under [GNU General Public License version 3](http://www.gnu.org/licenses/gpl.html).

The gtk-fortran logo uses the [GTK+ logo](http://commons.wikimedia.org/wiki/File:New_Gtk%2B.svg) (by Andreas Nilsson) and so is also under GNU Free Documentation License Version 1.2 or later & Creative Commons Attribution-Share Alike 3.0 Unported license. The font is [DejaVu Sans](http://dejavu-fonts.org/wiki/Main_Page), a font under a free license.


# FAQ
* Why GTK+ rather than Qt or wxWidgets ? We chose GTK+ because it is written in C, so the binding is easier than with C++.
* Is gtk-fortran only useful for GUI ? No because GTK+ includes the crossplatform GLib library which offers a lot of generic functions (regular expressions, random numbers, hash, strings, input/output...)


# Useful links
* [The GTK+ Project](http://www.gtk.org/)
* [GTK+ Reference Manual (version 2.24)](http://developer.gnome.org/gtk/stable/index.html)
* GTK+ 3: 
    * [Migrating from previous versions of GTK+](http://developer.gnome.org/gtk3/stable/migrating.html)
    * [GTK+ 3 Reference Manual](http://developer.gnome.org/gtk3/stable/)
* [GTK+ 2.0 Tutorial](http://library.gnome.org/devel/gtk-tutorial/stable/) in C language.
* [GTK+ Programming Forum](http://www.gtkforums.com/).
* [A french GTK+ forum (developpez.com)](http://www.developpez.net/forums/f377/general-developpement/programmation-linux/gtk/gtkp/)
* [Cairo documentation](http://cairographics.org/documentation/)
* [The Cairo graphics tutorial](http://zetcode.com/tutorials/cairographicstutorial/) in C language.
* [Gdk-pixbuf](http://openbooks.sourceforge.net/books/wga/graphics-gdk-pixbuf.html)
* Andrew Krause, [Foundations of GTK+ Development](http://www.gtkbook.com/), _Apress_, 2007, ISBN-13: 978-1-59059-793-4, 630pp, $49.99. You can download the C examples [here](http://www.apress.com/resource/bookfile/3438). And you can have a look at [the book on Google Books](http://books.google.com/books?id=L1BZZYRrqSgC&printsec=frontcover&dq=gtk%2B+development&hl=fr&ei=qOhfTdfKLsev8gO7zbBa&sa=X&oi=book_result&ct=result&resnum=1&ved=0CCkQ6AEwAA#v=onepage&q&f=false).
* [Pilib](http://pilib.beta-centauri.de/): this GTK+ / Fortran 9x project is not maintained anymore by Martin Hierholzer but its code can be inspiring.
* [gtk-sharp](https://github.com/mono/gtk-sharp): a Mono/.NET binding to GTK+, with examples, on github.
* [go-gtk](https://github.com/mattn/go-gtk): a Go binding to GTK+, with examples, on github.
* John Reid, [The New Features of Fortran 2003](ftp://ftp.nag.co.uk/sc22wg5/N1551-N1600/N1579.pdf), ISO/IEC JTC1/SC22/WG5 N1579.
* John Reid, [Interoperability with C](http://www.fortran.bcs.org/2002/interop.htm), an introduction to ISO_C_BINDING.

# Tools used in this project
* [GNU Fortran (gfortran)](http://gcc.gnu.org/fortran/). You can download the [last builds of gfortran (i686)](http://gfortran.org/download/i686/).
* Scripting languages: [Python](http://www.python.org/), [Perl](http://www.perl.org/).
* To test regular expressions:
    * [Kodos](http://kodos.sourceforge.net/features.html).
    * [regexxer](http://regexxer.sourceforge.net/).
* [Geany](http://www.geany.org/), a small and fast IDE for Linux and Windows.
* [git](http://git-scm.com/), the fast version control system.
    * Scott Chacon, [Pro Git](http://progit.org/book/), APress, 2009, a Creative Commons book.
* [CMake](http://www.cmake.org/), the cross-platform, open-source build system.
* [Meld](http://meld.sourceforge.net/), a visual diff and merge tool.
* [Linux Ubuntu](http://www.ubuntulinux.org/), [Debian](http://www.debian.org/), [Fedora](http://fedoraproject.org/), [Pardus](http://www.pardus.org.tr/eng/)...