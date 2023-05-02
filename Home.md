[[logo-gtk-fortran.png]]

The gtk-fortran project provides bindings to the Fortran language for the GTK libraries (GTK, Cairo, GdkPixbuf, GLib...) and is licensed under GNU GPLv3 (with GCC Runtime Library Exception 3.1, see [[Licenses]] for more details). Like GTK and Fortran, it is cross-platform (Linux, macOS, BSD, Windows).

With gtk-fortran you can build GTK graphical user interfaces (GUI), you can use GdkPixbuf to draw bitmaps, you can use Cairo to make vector graphics (on screen, in SVG files, PDF...) and also integrate scientific plotting via its additional PLplot interface. But it's not all about graphical interface, since you can also access the numerous functions of the generalist GLib library (regular expressions, hash, strings, hash tables, file utilities...).

The gtk-fortran library can either be built and installed with CMake or be used as a simple Fortran Package Manager fpm dependency. It is also available on [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock) for Linux and macOS. Its documentation and examples are designed to help you learn and use gtk-fortran and GTK.

You can ask support either in the Issues tab with the label "Support request" or in the [Fortran-lang Discourse](https://fortran-lang.discourse.group/).

<img src="gtk-fortran_developing.png" alt="gtk-fortran developing" width="1024">

# In this documentation

|     |     |
| --- | --- |
| [[Tutorials]] <br> Get started with gtk-fortran <br> (install it, write your first application...) | [[How-to]] <br> Step by step guides <br> for common tasks |
| [[Explanation]] <br> Understand the workings of gtk-fortran | [[Reference]] <br> Technical information, APIs... |

# News
* 2023-05-02: **release of gtk-fortran 4.4.0, with interfaces to GTK 4.10.3 and GLib 2.76.2.**
* 2023-04-22: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/saville_code) has been added in the gtk-fortran-extra repository (MIT license). It is a gtk-fortran application to encode a text using Peter Saville's color code.
* 2023-04-15: the gtk-fortran logo was updated. The blue color of the GTK cube, whose HSL (hue, saturation, lightness) values are (211, 49, 63), was replaced by a purple whose hue (270) is the same as the hue of the Fortran logo.
* 2023-04-04: a new [[How to hack the cfwrapper]] for people wanting to try it with other C libraries.
* 2022-11-10: release of gtk-fortran 4.3.0, with interfaces to GTK 4.8.2 and GLib 2.74.1.
* 2022-05-30: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/parallel_app) has been added in the gtk-fortran-extra repository (MIT license). It demonstrates how you can use modern Fortran parallel features (coarrays, events, teams, collective routines) with gtk-fortran. It computes a Buddhabrot.
* 2022-05-10: the wiki documentation is being refactored using the Diátaxis framework (Tutorials, How-to, Reference, Explanation).
* 2022-05-09: new [[How to start my own project from a gtk-fortran example?|Tutorial 6]], including license considerations.
* 2022-04-28: the HL documentation has been entirely updated.
* 2022-04-24: release of gtk-fortran 4.2.1, with interfaces to GTK 4.6.2 and GLib 2.72.1. Can now be used as a fpm dependency (see [Tutorial 5](https://github.com/vmagnin/gtk-fortran/wiki/Tutorial-5)). Also available on [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock).
* 2021-11-13: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/unknown_pleasures) has been added in the gtk-fortran-extra repository (MIT license). It is a Fortran generator of figures similar to the iconic Joy Division's _Unknown Pleasures_ cover (CP 1919 pulsar signal), using the Cairo library.


# Citing gtk-fortran

You can acknowledge the use of gtk-fortran by citing this paper:

> Vincent Magnin, James Tappin, Jens Hunger, Jerry De Lisle, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109
