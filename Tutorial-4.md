# How-to use Glade3 and gtkf-sketcher

**This how-to is for GTK 3 only.** Be patient, a RAD tool for GTK 4 is under active development: the [Cambalache](https://blogs.gnome.org/xjuan/) project was already in 0.8.1 version in December 2021. And concerning gtkf-sketcher, it was not fully ported to GTK 4.

## The GtkBuilder API

You have three solutions to create a GUI with gtk-fortran:

- hard-coding the GUI in Fortran, inspiring yourself with the gtk-fortran examples. In my opinion, it's better to first learn this way, in order to understand the GTK concepts.
- Using Glade to create a `.ui` XML file and use the GtkBuilder API,
- or write yourself your `.ui` file and use the [GtkBuilder API](https://developer.gnome.org/gtk3/stable/ch01s03.html)

Using GtkBuilder maybe be useful if you use many widgets in your API.

## The gtk-fortran code sketcher

`gtkf-sketcher` aims to be a tool for [rapid application development (RAD)](http://en.wikipedia.org/wiki/Rapid_application_development) and is inspired by the Freebasic code sketcher [GTKtobac2](http://www.freebasic-portal.de/downloads/ressourcencompiler/gtktobac2-2-0-131.html). It can be used to generate/update Fortran source code for an existing Glade3 GUI-XML file via gtk-fortran to implement cross-platform GUI widgets.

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
