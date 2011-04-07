The gtk-fortran project aims to offer scientists programming in Fortran a cross-platform library to build Graphical User Interfaces (GUI). Gtk-fortran is a partial GTK+ / Fortran binding 100% written in Fortran, thanks to the ISO_C_BINDING module for interoperability between C and Fortran, which is a part of the Fortran 2003 standard. GTK+ is a free software cross-platform graphical library available for Linux, Unix, Windows and MacOs X. 
 
Gtk-fortran offers currently an interface to nearly 8600 GTK+ functions (GTK, GDK, GdkPixbuf, Cairo, Pango, ATK, GLib, GObject, GIO). These interfaces were automatically created by a python script which parses the C header files of the GTK+ libraries (GTK+ 2.22). The second phase of the project is concentrating on testing and writing examples. You can join our small community to share knowledge, skills and code: just create a github account and you will be able to post messages.

[[notebooks.png|frame|alt=Notebooks example with gtk-fortran]]

More [[Screenshots]].

# News
* 04-06-2011: Added wiki pages on [[gtk_hl:-A-high-level-interface-for-Gtk-Fortran]].
* 04-05-2011: compilation time problem is being addressed in the test3 branch...
* 04-01-2011: First version of high level interface gtk-hl.f90 added, along with several demos (hl_*.f90) in examples.
* 03-22-2011: a new example list_demo.f90 using [GtkTreeView](http://library.gnome.org/devel/gtk/stable/GtkTreeView.html), contributed by James Tappin. You will need the new src/gtk-sup.f90 module.
* 03-21-2011: first tests with GTK+ 2.24 and GTK+ 3. See the [[Gtk3]] page.
* 03-20-2011: GtkAboutDialog widget added in bazaar.f90.
* 03-18-2011: new example notebooks.f90 contributed by Jens Hunger.
* 03-17-2011: all branches merged with the "master" branch.
* 03-15-2011: a temporary test branch has been created, where logical(c_bool) have been replaced by integer(c_int) in all the project, GTK+ using an int for the gboolean type. This branch will be merged with the devel branch when enough tested.
* 03-13-2011: bug correction in cfwrapper.py and gtk-auto.f90 => functions returning a gpointer now return a c_ptr instead of a c_funptr. 
* 03-13-2011: updated menu.f90, bazaar.f90 and gtkhello2.f90. Only the events callback functions must have an "event" argument. In gtkhello2.f90, there is an example of passing data to a callback function (jtappin contribution).
* 02-26-2011: A new example menu.f90 has been added. Enumerations are now automatically generated.
* 02-22-2011: array arguments are now implemented. Add a script to compile and run all examples.
* 02-21-2011: add links toward examples in the Screenshots page.
* 02-20-2011: add a list of tested widgets.
* 02-19-2011: add a bazaar.f90 example with many widgets.

# Installation
To download all the project files, click on _Source_ (top left), then just below _Switch branches_ to "master" (if there is more than one branch), then click on the _Downloads_ button on the right, then choose the .tar.gz or .zip archive depending on your system. 

The only files you really need are gtk.f90, gtk-auto.f90 and gtkenums-auto.f90 (and also gtk-sup.f90 for list_demo.f90). You can copy them in the same directory as your program or in a specific directory. Note that the gtk-auto.f90 is quite big. But you can also delete the `include "gtk-auto.f90"` statement in gtk.f90 and copy only the interfaces of the GTK+ functions you need in your program (see the compilation time problem below).

You need a Fortran compiler with the ISO_C_BINDING module. If your compiler is compliant with the Fortran 2003 standard, this module should be present.

## Linux
If you use the GNU Fortran compiler, a recent version of gfortran 4.6.0 is needed. The 4.6.0 20110107 experimental version is known to compile all the fortran files of the project under Linux Ubuntu 10.10 with GTK+ 2.22. After [downloading the install file](http://gfortran.org/download/i686/), you can install it by typing:
```bash
sudo tar -xzvf gfortran-4.6-20110107-linux-i686.tar.gz -C / 
```

The path to the compiler is then ```/usr/local/bin/gfortran```

You also need the GTK+ development files:
```bash
sudo apt-get install libgtk2.0-dev
```

Notes: 

* depending on your installation, you may also need the packages libmpc2 and libmpfr1ldbl.
* gtk-fortran has also been tested with the compilers:
    * Intel Fortran 12.0.0 on x86-ubuntu-maverick (bdsatish, 02-14-2011).
    * g95 version 0.93, Ubuntu x86_64 (bonanza, 02-17-2011).
    * g95 (2010-06-16 debian version), Ubuntu 10.10, 32 bits (vmagnin).

## Windows
All the examples were tested on the 13th Feb. 2011 under Windows 7 (32 bits) using gfortran 4.6.0 20110115 (experimental) and the dll of GIMP 2.6.11.


# Compilation
## Linux
If you put gtk.f90, gtk-auto.f90 and gtkenums-auto.f90 in the same directory as your program gtkhello2, you can compile and execute with:
```bash
gfortran gtk.f90 gtkhello2.f90 -o gtkhello2 `pkg-config --cflags --libs gtk+-2.0`
./gtkhello2.out
```

You can also compile gtk.f90 once for all and link with gtk.o your programs:
```bash
gfortran -c gtk.f90 `pkg-config --cflags --libs gtk+-2.0`
gfortran gtk.o gtkhello2.f90 -o gtkhello2 `pkg-config --cflags --libs gtk+-2.0`
./gtkhello2.out
```

## Windows
In this example, we have copied the dll of GIMP-2.0 from its bin directory:
```bash
gfortran gtk.f90 gtkhello2.f90 -L. -llibgtk-win32-2.0-0 -llibgdk-win32-2.0-0 -llibgobject-2.0-0 -llibcairo-2 -llibgdk_pixbuf-2.0-0
```

You may add or remove libraries in the command line depending on your needs.

## Compilation time
gtk-auto.f90 has become quite big, so the compiling time can be important and depends on the compiler. For example, if we compile the mandelbrot_pixbuf.f90 example with an Intel Atom 1.83GHz:

* gfortran 4.6.0 under Linux: 1'30''
* gfortran 4.6.0 under Windows 7: 9'46''
* g95 under Linux: 5'21''
* Intel Fortran 12: it has been reported to be very long also (about 10 minutes, but on another machine).

In the test3 branch gtk-auto.f90 has been divided into seven files and "ONLY" statements have been added to "USE" statements. Compiling is now far faster: a few seconds ! This branch will be merged when everything will be ok.
Advice: you should avoid to put a "use gtk" statement in a program or procedure if it contains already a "use" with another module also using gtk.

# Widgets
All these widgets and functions have been partially tested: [GtkWidget](http://library.gnome.org/devel/gtk/stable/GtkWidget.html), [GtkWindow](http://library.gnome.org/devel/gtk/stable/GtkWindow.html), [GtkContainer](http://library.gnome.org/devel/gtk/stable/GtkContainer.html), gtk_main_quit(), [g_signal_connect()](http://library.gnome.org/devel/gobject/stable/gobject-Signals.html), [GtkActionGroup](http://library.gnome.org/devel/gtk/stable/GtkActionGroup.html), [GtkUIManager](http://library.gnome.org/devel/gtk/stable/GtkUIManager.html), [GtkProgressBar](http://library.gnome.org/devel/gtk/stable/GtkProgressBar.html), [GtkTable](http://library.gnome.org/devel/gtk/stable/GtkTable.html), [GtkButton](http://library.gnome.org/devel/gtk/stable/GtkButton.html), [GtkLabel](http://library.gnome.org/devel/gtk/stable/GtkLabel.html), [GtkEntry](http://library.gnome.org/devel/gtk/stable/GtkEntry.html), [GtkTextView](http://library.gnome.org/devel/gtk/stable/GtkTextView.html), [GtkTextBuffer](http://library.gnome.org/devel/gtk/stable/GtkTextBuffer.html), [GtkScrolledWindow](http://library.gnome.org/devel/gtk/stable/GtkScrolledWindow.html), [GtkDrawingArea](http://library.gnome.org/devel/gtk/stable/GtkDrawingArea.html), [GtkFileChooserButton](http://library.gnome.org/devel/gtk/stable/GtkFileChooserButton.html), [GtkNotebook](http://library.gnome.org/devel/gtk/stable/GtkNotebook.html), [GtkAboutDialog](http://library.gnome.org/devel/gtk/stable/GtkAboutDialog.html), [GtkTreeView](http://library.gnome.org/devel/gtk/stable/GtkTreeView.html), [gdk-cairo-create()](http://library.gnome.org/devel/gdk/stable/gdk-Cairo-Interaction.html#gdk-cairo-create), [gdk_cairo_set_source_pixbuf](http://library.gnome.org/devel/gdk/stable/gdk-Cairo-Interaction.html#gdk-cairo-set-source-pixbuf),  cairo_set_line_width(), cairo_move_to(), cairo_line_to(), cairo_stroke(), cairo_set_source_rgb(), cairo_curve_to(), cairo_paint(), cairo_destroy(), [GdkPixbuf](http://library.gnome.org/devel//gdk-pixbuf/stable/gdk-pixbuf-gdk-pixbuf.html)...

# Known issues or limitations
* Very few GTK+ types are not yet implemented.
* Macro functions (#define) are not implemented. 
* Structures (struct) are not implemented.
* gstdio.h and giochannel.h were excluded because some functions are declared twice (UNIX and non UNIX systems for example).
* 83 functions with optional arguments ([variadic fuctions](http://en.wikipedia.org/wiki/Stdarg.h)) are not implemented. Some of these functions are also available with an array argument to solve binding problems (for example gtk_list_store_new / gtk_list_store_newv), but not all. See [http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs](http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs)
* Some enums are still missing, like GdkPixdataType.
* Enums could cause problem with 64 bits systems.
* g_signal_connect: should be declared as a function returning a c_long (handler_id).
* Missing deallocate in gtk_init() ? (g95 message when the program is quited).


# Roadmap
* The first phase (proof concept) is over.
* Second phase:
    * Automated tests are being implemented to verify that each kind of data is well passed in and out between Fortran and GTK+.
    * Writing more examples to test a maximum of widgets.
    * gtk-auto.f90 will be updated with GTK+ 2.24 when Ubuntu 11.04 is available.
    * A new branch will be created when GTK+ 3.0 is available in Ubuntu 11.04. For your applications to [be ready for migration to GTK+ 3](http://library.gnome.org/devel/gtk/unstable/gtk-migrating-2-to-3.html), avoid using deprecated functions, for example gdk_draw functions (use Cairo and GdkPixbuf functions instead for vectorial drawing and pixel drawing). See also [[http://library.gnome.org/devel/gtk/unstable/ch25s02.html]].
* One day ?
    * Currently, the interfaces are generated by parsing the C header files with a python script using regular expressions. But the parsing is not perfect. Perhaps we could use the [GObject Introspection project](http://live.gnome.org/GObjectIntrospection). The following command generates an XML file describing all the objects, parameters, enumerations, functions of the GTK library. Such a file could be parsed by a python script to generate a complete binding.
```bash
g-ir-generate /usr/lib/girepository-1.0/Gtk-2.0.typelib > gtk.xml
```
Or more simply, we can use the XML ".gir" files in /usr/share/gir-1.0/
But it seems Cairo is currently not supported.

# How can I help ?
* We need people compiling and running the examples under various OS (MacOS X and UNIX in particular), architectures (32/64 bits...) and with various Fortran compilers. The compilation time is an interesting data because the gtk-auto.f90 is quite big.
* You can write new examples or improve existing examples and share them with the community.
* If you master ISO_C_BINDING, you can verify the bindings in gtk-auto.f90: are the C types / Fortran types correspondences all correct ?
* If you have knowledge about GObject Introspection, your help can be precious for future versions.
* You can simply talk to your colleagues of this new possibility of creating Graphical User Interfaces for their Fortran programs.
* Put a link on your site to <https://github.com/jerryd/gtk-fortran/wiki>.


# History
This project is based on [Tobias Burnus' post on comp.lang.fortran](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/8e1f7777544fb580/49403d9bdbef53f9?q=#49403d9bdbef53f9
) newsgroup (2nd May 2007 13:10) where he gave a little example of a Fortran 2003 program creating a minimalist GUI (an empty GTK window !) using ISO_C_BINDING. Vincent Magnin posted a [message on the 27th December 2010](http://groups.google.com/group/comp.lang.fortran/browse_thread/thread/0024328717f38eb9) and got into contact with Jerry DeLisle on the 29th. They launched together the project in January 2011. Other contributors then joined: James Tappin, Jens Hunger...


# License
Gtk-fortran is licensed under [GNU General Public License version 3](http://www.gnu.org/licenses/gpl.html). 


# FAQ
* Why GTK+ rather than Qt or wxWidgets ? We chose GTK+ because it is written in C, so the binding is easier than with C++.
* Is gtk-fortran only useful for GUI ? No because GTK+ includes the crossplatform GLib library which offers a lot of generic functions (regular expressions, random numbers, hash, strings, input/output...)


# Useful links
* [The GTK+ Project](http://www.gtk.org/)
* [GTK+ Reference Manual (version 2.22.1)](http://library.gnome.org/devel/gtk/2.22/index.html)
* Migrating from GTK+ 2 to GTK+ 3: 
    * [[http://library.gnome.org/devel/gtk/unstable/gtk-migrating-2-to-3.html]]
    * [[http://library.gnome.org/devel/gtk/unstable/ch25s02.html]]
* [GTK+ 2.0 Tutorial](http://library.gnome.org/devel/gtk-tutorial/stable/) in C language.
* [GTK+ Programming Forum](http://www.gtkforums.com/forum-3.html).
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
* [Python programming language](http://www.python.org/).
* To test regular expressions:
    * [Kodos](http://kodos.sourceforge.net/features.html).
    * [regexxer](http://regexxer.sourceforge.net/).
* [Geany](http://www.geany.org/), a small and fast IDE for Linux and Windows.
* [git](http://git-scm.com/), the fast version control system.
    * Scott Chacon, [Pro Git](http://progit.org/book/), APress, 2009, a Creative Commons book.
* [Meld](http://meld.sourceforge.net/), a visual diff and merge tool.
* [Linux Ubuntu](http://www.ubuntulinux.org/).