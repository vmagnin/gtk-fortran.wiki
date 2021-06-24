Having built and installed gtk-fortran following the wiki instructions, you know need tutorials and how-to to learn programming with gtk-fortran.

# Our tutorials & how-to

## Prerequisites

* As you have built the gtk-fortran library, we can already suppose you have a quite "recent" Fortran compiler, i.e. implementing the ISO_C_BINDING module (Fortran 2003) and some Fortran 2008 functions. In those tutorials, we will use `gfortran`. See the [Fortran-lang.org compilers page](https://fortran-lang.org/compilers/) for other compilers.
* You need `pkg-config` (or `pkgconf`) because GTK is composed of many libraries. Such a tool will make easier writing the compilation command.
* You need a text editor and a terminal.
* You need to be familiar with Fortran basics. If you are not, the Fortran-lang community offers good tutorials: https://fortran-lang.org/learn/
* Being familiar with the C language is not compulsory but having some knowledge of the C types and especially C pointers and functions prototypes will help you understanding the GTK documentation and the gtk-fortran programming.
* Some tutorials are for GTK 3, but with the GTK 4 modifications given. Others are directly based on GTK 4.

## Tutorials & how-to list

* [[My first gtk-fortran application|Tutorial 1]] - My first gtk-fortran application. You will learn to create a GtkApplication with a window, some widgets and how to draw a bitmap image in Fortran.
* [[Drawing an image in a PNG file (without GUI)|Tutorial 2]] - Drawing an image in a PNG file (without GUI). You will learn to draw in a PNG file using only the GdkPixbuf library: only 45 lines of Fortran code to draw a beautiful coloured Sierpinski Triangle! 
* [[How to write a program also usable without GUI|Tutorial 3]] - How to write a gtk-fortran application that can be build with or without its GUI, in order to be executable on a machine where gtk-fortran is not installed.
* [[How-to use Glade3 and gtkf-sketcher|Tutorial 4]] to build more easily a complicated GUI.
* [[How to use fpm to build a gtk-fortran project|Tutorial 5]].

# More resources for learning gtk-fortran

## The gtk-fortran examples

You can begin by studying the examples available in the `examples/` directory (gtk3 branch), beginning by [gtkzero_gapp.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/gtkzero_gapp.f90) (just creates an empty GTK window) and [gtkhello.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/gtkhello.f90) (a window with two buttons). Those simple examples are heavily commented in order to help you learn the GTK basics.

Note that in GTK 4, the recommended way to write a GTK program is using GtkApplication like in the gtkzero_gapp.f90 example: in the gtk3 branch, it's the only example using GtkApplication. But try to follow this example for your own programs in order to ease the porting to GTK 4.

If you want to draw progressively a picture pixel by pixel during a scientific computation, [mandelbrot_pixbuf.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/mandelbrot_pixbuf.f90) is a good starting point. You can even simply create a PNG file without creating any GUI, by using the GdkPixbuf library: see [pixbuf_without_gui.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk3/examples/pixbuf_without_gui.f90).

## Some external docs about gtk-fortran
* [Programming in Modern Fortran](https://cyber.dabamos.de/programming/modernfortran/gtk.html) - A HyperText-based introduction to programming in Fortran 2003, 2008, and 2018 on Unix. In the "User Interfaces, Graphics, and Plotting" chapter, you will find gtk-fortran.
* [How to use GTK-Fortran with Code::Blocks IDE](http://cbfortran.sourceforge.net/gtk-fortran/)
* [Fortran Tools - Chapter 16: GTK](http://www.fortran.com/Fortran_Tools.pdf): this document edited by _The Fortran Company_ contains a chapter about programming GTK GUIs using the gtk-fortran High Level interface and shows how to use Glade & GTKBuilder to design a GUI.

# GTK resources

## GtkInspector

[GtkInspector](https://wiki.gnome.org/Projects/GTK/Inspector) is an incredible interactive debugging tool for your GTK applications. Type:

```bash
$ gsettings set org.gtk.Settings.Debug enable-inspector-keybinding true
```
then launch your GTK application. Put the focus on it and press CTRL+SHIFT+D to launch the GtkInspector (or CTRL+SHIFT+I to directly inspect the widget under the mouse cursor).

You can see and edit on the fly the properties of each widget, you can change the graphical theme, you can zoom on a widget, edit the CSS properties, and many other things.   
  
See that introduction tutorial: https://blog.gtk.org/tag/inspector/

and those Michael B.'s videos:

* [ GTK - GtkInspector Part-01](https://www.youtube.com/watch?v=8eaQYnel8QI)
* [ GTK - GtkInspector Part-02](https://www.youtube.com/watch?v=vIsf3C796Rg)

## GTK tutorials

Some good blogs to learn GTK:
* The awesome [Michael B. YouTube channel](https://www.youtube.com/channel/UCeZXCNsTodx0EPcAfc6s0Ew/playlists) offers **more than two hundreds video tutorials on GTK 3, and now GTK 4 (C language) !**
* [Gtk4 Tutorial for beginners](https://github.com/ToshioCP/Gtk4-tutorial): using C language.
* [GTK4 for Graphical User Interfaces, with the Nim Programming Language](http://ssalewski.de/gtkprogramming.html): a "book" about GTK 4 (around ~67 printed pages).
* [GtkDcoding - Musings of a GtkD Coder](https://gtkdcoding.com/)
* [GTK Glade C Programming Tutorial](https://prognotes.net/gtk-glade-c-programming/)

You can also launch `gtk3-demo` or `gtk4-demo` to run the official GTK examples and read their source code.

## Books

Books about GTK are rare. There is especially the Andrew Krause's book: the first one is about GTK 2 (excellent but now obsolete, oriented toward the C language), the second one is the GTK 3 edition but for Python:
* Andrew Krause, [Foundations of GTK+ Development](http://www.apress.com/9781590597934), _Apress_, 2007, ISBN-13: 978-1-59059-793-4, 630pp, $36.99 (eBook). You can download the C examples [here](http://www.apress.com/downloadable/download/sample/sample_id/537/). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=HG445pffavYC&printsec=frontcover&hl=fr#v=onepage&q&f=false).
* David Ashley, Andrew Krause, [Foundations of PyGTK Development - GUI Creation with Python](https://www.apress.com/gp/book/9781484241783), _Apress_, 2019, ISBN-13: 978-1-4842-4178-3, 563pp, $34.31. You can download the Python examples [here](https://github.com/Apress/foundations-of-pygtk-development). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=_QyBDwAAQBAJ&printsec=frontcover&dq=Foundations+of+PyGTK+Development&hl=fr&sa=X&ved=0ahUKEwiUrfzandHnAhVIz4UKHY3uBMUQ6AEIKTAA).

## GTK links
* GTK 3 documentation: 
    * [Getting Started with GTK+](https://developer.gnome.org/gtk3/stable/gtk-getting-started.html)
    * [Migrating from previous versions of GTK](http://developer.gnome.org/gtk3/stable/migrating.html)
    * [GTK 3 Reference Manual](http://developer.gnome.org/gtk3/stable/)
* GTK 4 documentation:
    * [All GTK libraries](https://docs.gtk.org/)
    * [GTK 4 itself](https://docs.gtk.org/gtk4/)
    * [The Widget Gallery](https://docs.gtk.org/gtk4/visual_index.html), to visually choose a widget.
    * In a terminal you can also launch the `gtk4-widget-factory` application to see and try all the GTK widgets, in three tabs.
* Drawing with GTK:
    * [Cairo documentation](http://cairographics.org/documentation/)
    * [The Cairo graphics tutorial](http://zetcode.com/tutorials/cairographicstutorial/) in C language.
    * [Gdk-pixbuf](https://docs.gtk.org/gdk-pixbuf/)
* [The official GTK Discourse Forum](https://discourse.gnome.org/c/platform/), to get help about GTK.
* [The GTK official blog](https://blog.gtk.org/).
* [The GTK Project](http://www.gtk.org/)
* Concerning designing a GUI, see [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/stable/).

## French ressources - Liens sur GTK ou Fortran en Français
* [Forum GTK de developpez.com](http://www.developpez.net/forums/f377/general-developpement/programmation-linux/gtk/gtkp/)
* [Forum Fortran de developpez.com](https://www.developpez.net/forums/f157/general-developpement/algorithme-mathematiques/programmation-parallele-calcul-scientifique-haute-performance-hpc/fortran/)
* [Cours d'interfaces graphiques d'Edouard Thiel](http://pageperso.lif.univ-mrs.fr/~edouard.thiel/ens/igra/index.html) (Université d'Aix-Marseille)
* [Introduction au fortran 90/95/2003/2008](http://wwwens.aero.jussieu.fr/lefrere/master/mni/f90+c/polyf90.pdf) : polycopié de Master de Jacques Lefrère, Université Pierre et Marie Curie Sorbonne Université, 13 novembre 2019.

# About ISO_C_BINDING (Fortran 2003)

You also need to have some knowledge about the Fortran 2003 ISO_C_BINDING module. The first of these link is a good short introduction to this subject:
* John Reid, [Interoperability with C](http://www.fortran.bcs.org/2002/interop.htm), an introduction to ISO_C_BINDING.
* John Reid, [The New Features of Fortran 2003](https://wg5-fortran.org/N1601-N1650/N1648.pdf).
* [Fortran 2008 Standard Draft (WD 1539-1)](http://www.j3-fortran.org/doc/year/10/10-007.pdf)
* Metcalf, Michael, John Ker Reid, and Malcolm Cohen. [*Modern Fortran Explained: Incorporating Fortran 2018*](https://oxford.universitypressscholarship.com/view/10.1093/oso/9780198811893.001.0001/oso-9780198811893). Numerical Mathematics and Scientific Computation. Oxford (England): Oxford University Press, 2018. ISBN-13: 9780198811893.	
* Richard J. Hanson, Tim Hopkins, _Numerical Computing with Modern Fortran._ Philadelphia: SIAM, 2013, ISBN 978-1-611973-11-2
* Arjen Markus, _Modern Fortran in Practice._ 1st ed. Cambridge: Cambridge University Press, 2012. http://dx.doi.org/10.1017/CBO9781139084796.
* Milan Curcic. *Modern Fortran - BUILDING EFFICIENT PARALLEL APPLICATIONS*, 2020.  ISBN 9781617295287, https://www.manning.com/books/modern-fortran
