gtk-fortran is a GTK+ / Fortran binding based on the ISO_C_BINDING module for interoperability between C and Fortran, which is a part of the Fortran 2003 standard. It means that you can create Graphical User Interfaces entirely written in Fortran. Moreover GTK+ is a crossplatform library available for Linux, Unix, Windows and MacOs X.

gtk-fortran offers interfaces to more than 7800 GTK+ functions (GTK, GDK, GdkPixbuf, Cairo, Pango) but some are still missing (some hundreds ?). These interfaces were automatically created by a python script which parses the C header files of the libraries.

# Version
A recent version of gfortran 4.6.0 is needed. The 4.6.0 20110107 experimental version is known to compile all the fortran files of the project under Linux Ubuntu 10.10 with GTK+ 2.22.


A new branch will be created when GTK+ 3.0 will be available.

# Compilation
If you put gtk.f90 and gtk-auto.f90 in the same directory as your program gtkhello2, you can compile with:

```bash
gfortran gtk.f90 gtkhello2.f90 -o gtkhello2 `pkg-config --cflags --libs gtk+-2.0`
```

The cfwrapper.py script is only necessary if you want to regenerate gtk-auto.f90 (just type python cfwrapper.py), for example if you use another version of GTK+.
Note that you can also delete the `include "gtk-auto.f90"` in gtk.f90 and copy only the interfaces you need.

# Known issues (devel branch)
* Parameters defined by "typedef enum" are not yet automatically interfaced.
* Some C types or GTK+ types are not yet implemented.
* GObject, GIO, ATK are not yet implemented.
* gstdio.h and giochannel.h were excluded because some functions are declared twice (UNIX and non UNIX systems for example).
* g_signal_connect_data: change the interface (6 arguments) ?
* Functions with optional arguments are not implemented.

# How can I help ?
We need people compiling and running under various OS, architectures and with various Fortran compilers, to find bugs.
You can also write new examples.

# History
This project is based on [Tobias Burnus' post on comp.lang.fortran](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/8e1f7777544fb580/49403d9bdbef53f9?q=#49403d9bdbef53f9
) newsgroup (2nd May 2007 13:10) where he gave a little example of a Fortran 2003 program creating an empty GTK window using ISO_C_BINDING. Vincent Magnin posted a [message on the 27th December 2010](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/0024328717f38eb9) and got into contact with Jerry DeLisle on the 29th. They launched together the project.

# License
gtk-fortran is licensed under GNU General Public License version 3. 

# Useful links:
* [The GTK+ Project](http://www.gtk.org/)
* [GTK+ Reference Manual (version 2.22.1)](http://library.gnome.org/devel/gtk/2.22/index.html)
* [GTK+ 2.0 Tutorial](http://library.gnome.org/devel/gtk-tutorial/stable/) in C language.
* [Cairo documentation](http://cairographics.org/documentation/)
* [The Cairo graphics tutorial](http://zetcode.com/tutorials/cairographicstutorial/) in C language.
* [Gdk-pixbuf](http://openbooks.sourceforge.net/books/wga/graphics-gdk-pixbuf.html)
* Andrew Krause, [Foundations of GTK+ Development](http://www.gtkbook.com/), _Apress_, 2007.
* [GNU Fortran (gfortran)](http://gcc.gnu.org/fortran/)
* [Last builds of gfortran (i686)](http://gfortran.org/download/i686/)
* John Reid, [The New Features of Fortran 2003](ftp://ftp.nag.co.uk/sc22wg5/N1551-N1600/N1579.pdf), ISO/IEC JTC1/SC22/WG5 N1579.





