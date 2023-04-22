Once you will have created your first gtk-fortran toy applications, you will need to use more widgets and GTK advanced features. Learning by reading and playing with gtk-fortran and GTK examples is a good way.

## The gtk-fortran examples

Let's have a look at some gtk-fortran examples available in the `examples/` and `plplot/` directories.

### The most basic examples

Take [gtkzero_gapp.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/gtkzero_gapp.f90) as a starting point. It just creates an empty GTK window with around 30 lines of Fortran code:

![An empty gtk-fortran window](https://github.com/vmagnin/gtk-fortran/blob/gtk4/screenshots/gtkzero-kubuntu_19.10.png)

Then have a look at [gtkhello.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/gtkhello.f90) which opens a window with two buttons. You will see how you can create buttons, arrange them in a box container and link them to callback functions.

![A gtk-fortran window with two buttons](https://github.com/vmagnin/gtk-fortran/blob/gtk4/screenshots/gtkhello-kubuntu_19.10.png)

These two examples are heavily commented in order to help you learn the GTK basics.

### Bitmap drawing examples

If you want to draw progressively a picture pixel by pixel during a long scientific computation, you should first work on the [[Drawing an image in a PNG file (without GUI)|Tutorial 2]] short tutorial to discover the GdkPixbuf library. Then the [mandelbrot_pixbuf.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/mandelbrot_pixbuf.f90) will show you how a GdkPixbuf can be drawn on a [GtkDrawingArea](https://docs.gtk.org/gtk4/class.DrawingArea.html) via Cairo.

<img src="https://github.com/vmagnin/gtk-fortran/blob/gtk4/screenshots/mandelbrot-gtk-fortran.png" alt="Mandelbrot set plotted with gtk-fortran on macOS" width="250">

### Cairo vectorial drawing examples

The simplest example to learn to make vector graphics is the [cairo-basics.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/cairo-basics.f90) example, which just open a window and draws lines, circles, bezier curves and text using the [Cairo library](https://www.cairographics.org/). It draws on screen but also in a SVG file and a PDF file:

<img src="https://github.com/vmagnin/gtk-fortran/blob/gtk4/screenshots/cairo-basics-gtk-fortran.png" alt="gtk-fortran Cairo basics example (Ubuntu)" width="250">

The `cairo-tests.f90` example demonstrates it is possible to mix bitmap and vectorial drawing on the same GtkDrawingArea.

### Graphical User Interface

When you will feel ready to work on more complicated graphical user interfaces, the [julia_pixbuf.f90](https://github.com/vmagnin/gtk-fortran/blob/gtk4/examples/julia_pixbuf.f90) will be a good starting point. It combines bitmap drawing, buttons, combo-boxes, spin buttons, grid layout, text view, tabs, etc.

<img src="https://github.com/vmagnin/gtk-fortran/blob/gtk4/screenshots/julia_pixbuf_fedora15.png" alt="The julia_pixbuf gtk-fortran example" width="250">


## The GTK examples

You can also run the `gtk4-demo` command (`gtk-4-examples` package in Ubuntu) to launch each official GTK example and read directly its C source code.
