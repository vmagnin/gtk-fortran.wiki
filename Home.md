[[logo-gtk-fortran.png]]

gtk-fortran is a cross-platform library to build Graphical User Interfaces (GUI), licensed under GNU GPL 3 with the additional permissions described in the GCC Runtime Library Exception version 3.1. It is a partial GTK / Fortran binding using the C interoperability features of modern Fortran to offer interfaces to around 10000 GTK functions (GTK, GDK, GdkPixbuf, Cairo, Pango, GLib, GObject, GIO... and also GSK and graphene in GTK 4).

Note that gtk-fortran goes beyond programming GUI:

* GTK includes the crossplatform GLib library which offers a lot of generic functions (regular expressions, hash, strings, hash tables, input/output...),
* and gtk-fortran offers also an interface to PLplot.

Although mainly developed under Linux, you can easily use it under Windows via MSYS2 or WSL. It runs also under UNIX systems like BSD, macOS and Raspbian on the Raspberry Pi. It can either be built and installed with CMake or be used as a fpm dependency. The documentation and the examples will help you learn and use gtk-fortran and GTK.

<img src="gtk-fortran_developing.png" alt="gtk-fortran developing" width="1024">

You will find some [[screenshots]] on the wiki and more in the `screenshots` directory. You can also watch this [gtk-fortran Quick start guide video](https://www.youtube.com/watch?v=2da95SDUs9I), this [short video under macOS](https://www.youtube.com/watch?v=eVtvsHUMhPs), or this [video under Windows](https://www.youtube.com/watch?v=WWY3SiVq3V8) posted by gtk-fortran users.

# In this documentation

|     |     |
| --- | --- |
| [[Tutorials]] <br> Get started with gtk-fortran <br> (installation, writing your first application, etc.) | [[How-to]] <br> Guides for common tasks |
| [[Explanation]] <br> What is gtk-fortran | [[Reference]] <br> Technical information, APIs... |

# News
* 2022-05-10: the wiki documentation is being refactored using the Diátaxis framework (Tutorials, How-to, Reference, Explanation).
* 2022-05-09: new [[How to start my own project from a gtk-fortran example?|Tutorial 6]], including license considerations.
* 2022-04-28: the HL documentation has been entirely updated.
* 2022-04-24: **release of gtk-fortran 4.2.1, with interfaces to GTK 4.6.2 and GLib 2.72.1. Can now be used as a fpm dependency** (see [Tutorial 5](https://github.com/vmagnin/gtk-fortran/wiki/Tutorial-5)). Also available on [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock).
* 2021-11-13: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/unknown_pleasures) has been added in the gtk-fortran-extra repository (MIT license). It is a Fortran generator of figures similar to the iconic Joy Division's _Unknown Pleasures_ cover (CP 1919 pulsar signal), using the Cairo library.
* 2021-06-03: a new repository https://github.com/vmagnin/gtk-fortran-extra offers more examples (under MIT license) demonstrating how you can obtain an application that can be built with or without its GUI.
* 2020-09-03: the video of our presentation at _FortranCon 2020_ is now online: [gtk-fortran: a GTK / Fortran binding](https://www.youtube.com/watch?v=G-3pJa081F0).

# Citing gtk-fortran
gtk-fortran is entirely free (as in _free beer_ and _freedom_), but you can acknowledge the use of gtk-fortran by citing the following publication:

Vincent MAGNIN, James TAPPIN, Jens HUNGER, Jerry DE LISLE, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109

[![DOI](http://joss.theoj.org/papers/10.21105/joss.01109/status.svg)](https://doi.org/10.21105/joss.01109)
