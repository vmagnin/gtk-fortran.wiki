The gtk-fortran project aims to offer scientists programming in Fortran a cross-platform library to build Graphical User Interfaces (GUI). Gtk-fortran is a partial GTK+ / Fortran binding 100% written in Fortran, thanks to the ISO_C_BINDING module for interoperability between C and Fortran, which is a part of the Fortran 2003 standard. GTK+ is a free software cross-platform graphical library available for Linux, Unix, Windows and MacOs X. 
 
gtk-fortran offers currently an interface to around 8800 GTK+ 2.24 and 8450 GTK+ 3.0 functions (GTK, GDK, GdkPixbuf, Cairo, Pango, ATK, GLib, GObject, GIO). These interfaces were automatically created by a python script which parses the C header files of the GTK+ libraries. gtk-fortran has already been tested under Linux, Mac OS X, Windows 7, on 32 bits and 64 bits machines, and on Big-endian and Little-endian machines.

The second phase of the project is now concentrating on testing and writing examples. You can join our small community to share knowledge, skills and code: just create a github account and you will be able to post messages.

[[hl_dialog.png|frame|alt=hl_dialog.f90 example with gtk-fortran on Mac OS X 10.6.7]]

More [[Screenshots]].

# News
* 04-18-2011: gtk-fortran has been tested on Mac OS X !
* 04-13-2011: Added ComboBox interface to `gtk-hl.f90`.
* 04-12-2011: Added high-level interfaces for sliders, spin boxes and text view (and example codes).
* 04-11-2011: gtk-fortran is now GTK+ 3.0 ready ! All the examples compile and run under Linux. See the [[Gtk3]] page.
* 04-09-2011: (gtk3 branch) new unix-print-auto.f90 module (unix-print is in a new directory in /usr/include/gtk-3.0/). => 8466 GTK+ 3.0 interfaces.
* 04-08-2011: a new branch gtk3 has been created to prepare migration to GTK+ 3.0. 
* 04-08-2011: examples now compile ten times faster. The whole gtk-fortran+examples can be compiled in one minute using test.sh under Linux.
* 04-06-2011: Added wiki pages on [[gtk_hl:-A-high-level-interface-for-Gtk-Fortran]].
* 04-01-2011: First version of high level interface gtk-hl.f90 added, along with several demos (hl_*.f90) in examples.
* 03-22-2011: a new example list_demo.f90 using [GtkTreeView](http://library.gnome.org/devel/gtk/stable/GtkTreeView.html), contributed by James Tappin. You will need the new src/gtk-sup.f90 module.
* 03-20-2011: GtkAboutDialog widget added in bazaar.f90.
* 03-18-2011: new example notebooks.f90 contributed by Jens Hunger.

[[Older news]]

# Installation
First, you need a Fortran compiler with the ISO_C_BINDING module. If your compiler is compliant with the Fortran 2003 standard, this module should be present. Else you can download gfortran, a free software compiler (see the links at the bottom of this page).

To download all the project files, click on _Source_ (top left), then just below _Switch branches_ to "master" if you use GTK+ 2 or "gtk3" for GTK+ 3, then click on the _Downloads_ button on the right, then choose the .tar.gz or .zip archive depending on your system. The only files you absolutely need are gtk.f90 and the *-auto.f90 files. You can copy them in the same directory as your program or in a specific directory.

gtk-sup.f90 and gtk-hl.f90 are needed for list_demo.f90 and the hl-*.f90 files (see  [[gtk_hl:-A-high-level-interface-for-Gtk-Fortran]]).

The usemodules.py python script can be useful to find which GTK+ functions are used in your programs (see advices to lower compilation time). Python scripts have been tested under Linux with python 2.6.6 and 2.7.1.

## Linux
If you use the GNU Fortran compiler, you need gfortran 4.6.0 or higher. After [downloading the install file](http://gfortran.org/download/i686/), you can install it by typing something like:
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
Most of the examples were tested under Windows 7 (32 bits) using gfortran 4.6.0 20110115 (experimental) and the dll of GIMP 2.6.11 (GTK+ 2.16.6). Copy the dll in your src directory.

For high-level examples you need GTK+ 2.18 or higher.

## Mac OS X
The examples were tested under Mac OS X 10.6.7 (Darwin 10.7.0 on x86_64), with the quartz version of GTK2. gtk2 and gfortran 4.6 were built using macports. 


# Compilation
## Linux
See the test.sh bash script to compile all the library and all examples.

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

# Widgets
All these widgets and functions have been partially tested: [GtkWidget](http://library.gnome.org/devel/gtk/stable/GtkWidget.html), [GtkWindow](http://library.gnome.org/devel/gtk/stable/GtkWindow.html), [GtkContainer](http://library.gnome.org/devel/gtk/stable/GtkContainer.html), gtk_main_quit(), [g_signal_connect()](http://library.gnome.org/devel/gobject/stable/gobject-Signals.html), [GtkActionGroup](http://library.gnome.org/devel/gtk/stable/GtkActionGroup.html), [GtkUIManager](http://library.gnome.org/devel/gtk/stable/GtkUIManager.html), [GtkProgressBar](http://library.gnome.org/devel/gtk/stable/GtkProgressBar.html), [GtkTable](http://library.gnome.org/devel/gtk/stable/GtkTable.html), [GtkButton](http://library.gnome.org/devel/gtk/stable/GtkButton.html), [GtkLabel](http://library.gnome.org/devel/gtk/stable/GtkLabel.html), [GtkEntry](http://library.gnome.org/devel/gtk/stable/GtkEntry.html), [GtkTextView](http://library.gnome.org/devel/gtk/stable/GtkTextView.html), [GtkTextBuffer](http://library.gnome.org/devel/gtk/stable/GtkTextBuffer.html), [GtkScrolledWindow](http://library.gnome.org/devel/gtk/stable/GtkScrolledWindow.html), [GtkDrawingArea](http://library.gnome.org/devel/gtk/stable/GtkDrawingArea.html), [GtkFileChooserButton](http://library.gnome.org/devel/gtk/stable/GtkFileChooserButton.html), [GtkNotebook](http://library.gnome.org/devel/gtk/stable/GtkNotebook.html), [GtkAboutDialog](http://library.gnome.org/devel/gtk/stable/GtkAboutDialog.html), [GtkTreeView](http://library.gnome.org/devel/gtk/stable/GtkTreeView.html), [gdk-cairo-create()](http://library.gnome.org/devel/gdk/stable/gdk-Cairo-Interaction.html#gdk-cairo-create), [gdk_cairo_set_source_pixbuf](http://library.gnome.org/devel/gdk/stable/gdk-Cairo-Interaction.html#gdk-cairo-set-source-pixbuf),  cairo_set_line_width(), cairo_move_to(), cairo_line_to(), cairo_stroke(), cairo_set_source_rgb(), cairo_curve_to(), cairo_paint(), cairo_destroy(), [GdkPixbuf](http://library.gnome.org/devel//gdk-pixbuf/stable/gdk-pixbuf-gdk-pixbuf.html)...

# Known issues or limitations
* Very few GTK+ types are not yet implemented.
* Macro functions (#define) are not implemented. 
* Structures (struct) are not implemented.
* gstdio.h and giochannel.h were excluded because some functions are declared twice (UNIX and non UNIX systems for example).
* 85 functions with optional arguments ([variadic fuctions](http://en.wikipedia.org/wiki/Stdarg.h)) are not implemented. Some of these functions are also available with an array argument to solve binding problems (for example gtk_list_store_new / gtk_list_store_newv), but not all. See [http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs](http://live.gnome.org/GObjectIntrospection/WritingBindingableAPIs)
* Some enums are still missing, like GdkPixdataType.
* Enums could cause problem with 64 bits systems.
* All enums are in the gtk module. It would be better either to dispatch them in the right modules or to create an enums module.
* g_signal_connect: should have been be declared as a function returning a c_long (handler_id).
* Missing deallocate in gtk_init() ? (g95 message when the program is quited).


# Roadmap
* The first phase (proof concept) is over.
* Second phase:
    * Writing more examples to test a maximum of widgets.
* Future:
    * Currently, the interfaces are generated by parsing the C header files with a python script using regular expressions. But the parsing is not perfect. Perhaps we could use the [GObject Introspection project](http://live.gnome.org/GObjectIntrospection). The XML ".gir" files in /usr/share/gir-1.0/ could be parsed by a python script to generate a more complete binding. But it seems Cairo is currently not supported.

# How can I help ?
* We need people compiling and running the examples under various OS, architectures (32/64 bits...) and with various Fortran compilers. You can signal bugs.
* You can write new examples or improve existing examples and share them with the community.
* If you have knowledge about GObject Introspection, your help can be precious for future versions.
* You can simply talk to your colleagues of this new possibility of creating Graphical User Interfaces for their Fortran programs.
* Put a link on your site to <https://github.com/jerryd/gtk-fortran/wiki>, and include the "gui" and "graphical user interface" keywords. It will improve the pagerank of the project in search engines.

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
* [GTK+ Reference Manual (version 2.24)](http://developer.gnome.org/gtk/stable/index.html)
* GTK+ 3.0: 
    * [Migrating from previous versions of GTK+](http://developer.gnome.org/gtk3/stable/migrating.html)
    * [GTK+ 3.0 Reference Manual](http://developer.gnome.org/gtk3/stable/)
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