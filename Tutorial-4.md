# Creating your GUI with Cambalache

You have three solutions to create a GUI with gtk-fortran:

1. hard-coding the GUI in Fortran, taking inspiration from the gtk-fortran examples.
2. Writing a `.ui` XML file describing your GUI and use the [GtkBuilder API](https://docs.gtk.org/gtk4/class.Builder.html), taking inspiration from the example `gtkbuilder2.f90`. You can even prompt an AI agent to generate the `.ui` file describing the GUI you need.
3. Using Cambalache to graphically design your GUI and export the corresponding `.ui` XML file to use with the GtkBuilder API.

[Cambalache](https://gitlab.gnome.org/jpu/cambalache) is a [rapid application development (RAD)](http://en.wikipedia.org/wiki/Rapid_application_development) tool, replacing the former Glade. It can generate UI files for GTK3 and GTK4.

This tutorial is about the solutions 2) and 3), and you will discover how our gtkf-sketcher tool can help.

## The GtkBuilder API

Using GtkBuilder maybe be useful if you use many widgets in your API: you can design your GUI using the UI designer Cambalache, then save it to a GktBuilder XML-file. In your gtk-fortran application, you will use the [gtk_builder_add_from_file()](https://docs.gtk.org/gtk4/method.Builder.add_from_file.html) function (or [gtk_builder_new_from_file()](https://docs.gtk.org/gtk3/method.Builder.add_from_file.html) in GTK3) to build the GUI on the fly. Of course, the callback functions of your GUI will not be in the XML file: you will have to code them in Fortran, using the same names as defined in the XML-file. Our `gtkf-sketcher` tool (inspired by the Freebasic code sketcher [GTKtobac2](http://www.freebasic-portal.de/downloads/ressourcencompiler/gtktobac2-2-0-131.html)) can ease the pain by automatically generating sketches of those Fortran callback functions.

Be careful with the names of callback functions in the GktBuilder XML-file: remember that Fortran is not case sensitive but C is. Using lowercase names in  the Fortran program is a simple way to avoid some headaches! Another solution is to use the `name` parameter to tell which name the Fortran compiler will expose to the C side, for example: `bind(c, name="button2Clicked")`

## Playing with gtkf-sketcher

gtkf-sketcher comes with an example XML file named `example.ui` (or `example.glade` in the gtk3 branch). You can learn to use gtkf-sketcher by playing with it:

- go into the `gtk-fortran/build/sketcher/` directory and run `./gtkf-sketcher`
- From its _File>Open_ menu, load the `example.ui` file available in the same directory (do not choose the `gtkf-sketcher.ui` which is the file used to build the GUI of gtkf-sketcher itself!).
- In the _Info_ tab, the content of the `example.ui` file is analyzed.
- Keep the default options available in the _Options_ tab and go directly to the _Output_ tab.
- Click on the _Write Files_ button.
- In the terminal, go inside the `gtk-fortran/build/sketcher/example` directory where gtkf-sketcher has generated the Fortran files of the example application:
```bash
gtk-fortran/build/sketcher/example$ ls -1 *.f90
example.f90
handler_button2clicked.f90
handler_delete_event.f90
handler_destroy.f90
handler_hello.f90
```

- Compile and execute the example application: 
```bash
$ gfortran -rdynamic example.f90 -o example $(pkg-config --cflags --libs gtk-4-fortran)
$ ./example
```
The `-rdynamic` option is necessary as dynamic linking will be made by the GtkBuilder API as it reads the UI file. 
- You can see a basic application with three buttons: Button1, Button2, Exit.

Now you can start your application starting from this example!
