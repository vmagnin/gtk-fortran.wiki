# Version
A recent version of gfortran 4.6.0 is needed. 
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


