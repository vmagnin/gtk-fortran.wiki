Having built and installed gtk-fortran following the wiki instructions, you now need tutorials and how-to to learn programming with gtk-fortran.

# Our tutorials & how-to

## Prerequisites

* As you have built the gtk-fortran library, we can already suppose you have a modern Fortran compiler implementing the `iso_c_binding` module (Fortran 2003) and some Fortran 2008 functions. In those tutorials, we will use `gfortran`. See the [Fortran-lang.org compilers page](https://fortran-lang.org/compilers/) for other compilers.
* You need `pkg-config` (or `pkgconf`) because GTK is composed of many libraries. Such a tool will make easier writing the compilation command.
* You need a text editor and a terminal.
* You need to be familiar with Fortran basics. If you are not, the Fortran-lang community offers good tutorials: https://fortran-lang.org/learn/
* Being familiar with the C language is not compulsory but having some knowledge of the C types and especially C pointers and functions prototypes will help you understanding the GTK documentation and the gtk-fortran programming.
* Most tutorials are for GTK 4, but with the GTK 3 modifications given.

## Tutorials & how-to list

* [[Installation]]: everything needed to install gtk-fortran on your machine (branches, dependencies) with detailed instructions for Linux, Windows, macOS and FreeBSD.
* [[My first gtk-fortran application|Tutorial 1]] - My first gtk-fortran application. You will create a GtkApplication with a window, some widgets and how to draw a bitmap image in Fortran.
* [[Drawing an image in a PNG file (without GUI)|Tutorial 2]] - Drawing an image in a PNG file (without GUI). You will draw in a PNG file using only the GdkPixbuf library: only 45 lines of Fortran code to draw a beautiful coloured Sierpinski Triangle! 
* [[How to write a program also usable without GUI|Tutorial 3]] - How to write a gtk-fortran application that can be build with or without its GUI, in order to be executable on a machine where gtk-fortran is not installed.
* [[How-to use Glade3 and gtkf-sketcher|Tutorial 4]] to build more easily a complicated GUI (GTK 3 only).
* [[How to use gtk-fortran as a fpm dependency|Tutorial 5]].
* [[How to start my own project from a gtk-fortran example?|Tutorial 6]].

# More resources for learning gtk-fortran

## The gtk-fortran examples

You can begin by studying the examples available in the `examples/` directory, beginning by [gtkzero_gapp.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/gtkzero_gapp.f90) (just creates an empty GTK window) and [gtkhello.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/gtkhello.f90) (a window with two buttons). Those simple examples are heavily commented in order to help you learn the GTK basics.

Note that in GTK 4, the recommended way to write a GTK program is using GtkApplication like in the `gtkzero_gapp.f90` example: in the gtk3 branch, it's the only example using GtkApplication. But if you use GTK 3, try to follow this example for your own programs in order to ease the porting to GTK 4.

If you want to draw progressively a picture pixel by pixel during a scientific computation, [mandelbrot_pixbuf.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/mandelbrot_pixbuf.f90) is a good starting point. You can even simply create a PNG file without creating any GUI, by using the GdkPixbuf library: see [pixbuf_without_gui.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/pixbuf_without_gui.f90).

## Some external docs about gtk-fortran
* [Programming in Modern Fortran](https://cyber.dabamos.de/programming/modernfortran/gtk.html) - A HyperText-based introduction to programming in Fortran 2003, 2008, and 2018 on Unix. In the "User Interfaces, Graphics, and Plotting" chapter, you will find gtk-fortran.
* [How to use GTK-Fortran with Code::Blocks IDE](http://cbfortran.sourceforge.net/gtk-fortran/).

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

You can also launch `gtk4-demo` to run the official GTK examples and read their source code.

## Books

Books about GTK are rare. There is especially the Andrew Krause's book: the first one is about GTK 2 (excellent but now obsolete, oriented toward the C language), the second one is the GTK 3 edition but for Python:

* Andrew Krause, [Foundations of GTK+ Development](http://www.apress.com/9781590597934), _Apress_, 2007, ISBN-13: 978-1-59059-793-4, 630pp, $36.99 (eBook). You can download the C examples [here](http://www.apress.com/downloadable/download/sample/sample_id/537/). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=HG445pffavYC&printsec=frontcover&hl=fr#v=onepage&q&f=false).
* David Ashley, Andrew Krause, [Foundations of PyGTK Development - GUI Creation with Python](https://www.apress.com/gp/book/9781484241783), _Apress_, 2019, ISBN-13: 978-1-4842-4178-3, 563pp, $34.31. You can download the Python examples [here](https://github.com/Apress/foundations-of-pygtk-development). And you can have a look at [the book on Google Books](https://books.google.fr/books?id=_QyBDwAAQBAJ&printsec=frontcover&dq=Foundations+of+PyGTK+Development&hl=fr&sa=X&ved=0ahUKEwiUrfzandHnAhVIz4UKHY3uBMUQ6AEIKTAA).

## GTK links
* GTK 4 documentation:
    * [All GTK libraries](https://docs.gtk.org/)
    * [GTK 4 itself](https://docs.gtk.org/gtk4/)
    * [The Widget Gallery](https://docs.gtk.org/gtk4/visual_index.html), to visually choose a widget.
    * In a terminal you can also launch the `gtk4-widget-factory` application to see and try all the GTK widgets, in three tabs.
* Drawing with GTK:
    * [Cairo documentation](http://cairographics.org/documentation/)
    * [Gdk-pixbuf](https://docs.gtk.org/gdk-pixbuf/)
* [GTK 3 documentation](https://docs.gtk.org/gtk3/)
* [The official GTK Discourse Forum](https://discourse.gnome.org/c/platform/), to get help about GTK.
* [The GTK official blog](https://blog.gtk.org/).
* [The GTK Project](http://www.gtk.org/)
* Concerning designing a GUI, see [GNOME Human Interface Guidelines](https://developer-old.gnome.org/hig/stable/).
* [Cambalache](https://blogs.gnome.org/xjuan/), the new RAD tool for GTK 4 is under active development.

## French ressources - Liens sur GTK et Fortran en Français
* [Forum GTK de developpez.com](https://www.developpez.net/forums/f336/c-cpp/bibliotheques/gtkp/)
* [Forum Fortran de developpez.com](https://www.developpez.net/forums/f157/general-developpement/algorithme-mathematiques/programmation-parallele-calcul-scientifique-haute-performance-hpc/fortran/)
* [Cours d'interfaces graphiques d'Edouard Thiel](http://pageperso.lif.univ-mrs.fr/~edouard.thiel/ens/igra/index.html) (Université d'Aix-Marseille)
* [Introduction au fortran 90/95/2003/2008](http://wwwens.aero.jussieu.fr/lefrere/master/mni/f90+c/polyf90.pdf) : polycopié de Master de Jacques Lefrère, Université Pierre et Marie Curie Sorbonne Université, 13 novembre 2019.

# About modern Fortran interoperability with C features

You also need to have some knowledge about the interoperability with C of modern Fortran. The first of these link is a good short introduction on this subject:

* John Reid, [Interoperability with C](http://www.fortran.bcs.org/2002/interop.htm).
* John Reid, [The New Features of Fortran 2003](https://wg5-fortran.org/N1601-N1650/N1648.pdf).
* [Fortran 2008 Standard Draft (WD 1539-1)](http://www.j3-fortran.org/doc/year/10/10-007.pdf)
* Metcalf, Michael, John Ker Reid, and Malcolm Cohen. [*Modern Fortran Explained: Incorporating Fortran 2018*](https://oxford.universitypressscholarship.com/view/10.1093/oso/9780198811893.001.0001/oso-9780198811893). Numerical Mathematics and Scientific Computation. Oxford (England): Oxford University Press, 2018. ISBN-13: 9780198811893.	
* Richard J. Hanson, Tim Hopkins, _Numerical Computing with Modern Fortran._ Philadelphia: SIAM, 2013, ISBN 978-1-611973-11-2
* Arjen Markus, _Modern Fortran in Practice._ 1st ed. Cambridge: Cambridge University Press, 2012. http://dx.doi.org/10.1017/CBO9781139084796.
* Milan Curcic. *Modern Fortran - BUILDING EFFICIENT PARALLEL APPLICATIONS*, 2020.  ISBN 9781617295287, https://www.manning.com/books/modern-fortran
