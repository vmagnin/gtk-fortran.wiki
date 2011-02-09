gtk-fortran is a GTK+ / Fortran binding based on the ISO_C_BINDING module which ease the interoperability between C and Fortran. It is a part of the Fortran 2003 standard, which means that you can now create graphics applications entirely written in Fortran. Moreover GTK+ is a crossplatform library available for Linux, Windows, MacOs X...

# Version
A recent version of gfortran 4.6.0 is needed. The 4.6.0 20110107 experimental version is known to compile all the fortran files of the project.
The gtk-auto.f90 file is currently generated with GTK+ 2.22. 

# Compilation
If you put gtk.f90 and gtk-auto.f90 in the same directory as your program, you can compile with:
gfortran gtk.f90 gtkhello2.f90 -o gtkhello2 `pkg-config --cflags --libs gtk+-2.0`

The cfwrapper.py script is only necesssary if you want to regenerate gtk-auto.f90 (just type python cfwrapper.py), for example if you use another version of GTK+.

# Useful links:
* [GTK+ Reference Manual (version 2.22.1)](http://library.gnome.org/devel/gtk/2.22/index.html)
* [GTK+ 2.0 Tutorial](http://library.gnome.org/devel/gtk-tutorial/stable/) in C langage.
* [Cairo documentation](http://cairographics.org/documentation/)
* [The Cairo graphics tutorial](http://zetcode.com/tutorials/cairographicstutorial/) in C langage.
* [Gdk-pixbuf](http://openbooks.sourceforge.net/books/wga/graphics-gdk-pixbuf.html)
* Andrew Krause, [Foundations of GTK+ Development](http://www.gtkbook.com/), _Apress_, 2007.
* [GNU Fortran (gfortran)](http://gcc.gnu.org/fortran/)
* [Last builds of gfortran (i686)](http://gfortran.org/download/i686/)



