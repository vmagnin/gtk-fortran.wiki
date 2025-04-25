[[logo-gtk-fortran.png]]

The gtk-fortran project provides bindings to the Fortran language for the GTK libraries (GTK, Cairo, GdkPixbuf, GLib...) and is licensed under GNU GPLv3 (with GCC Runtime Library Exception 3.1, see [[Licenses]] for more details). Like GTK and Fortran, it is cross-platform (Linux, macOS, BSD, Windows, Raspberry Pi).

With gtk-fortran you can build GTK graphical user interfaces (GUI), you can use GdkPixbuf to draw bitmaps, you can use Cairo to make vector graphics (on screen, in SVG files, PDF...) and also integrate scientific plotting via its additional PLplot interface. But it's not all about graphical interface, since you can also access the numerous functions of the generalist GLib library (regular expressions, hash, strings, hash tables, file utilities...). You can even play media files.

The gtk-fortran library can either be built and installed with CMake or be used as a simple Fortran Package Manager fpm dependency. It is also available on [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock) for Linux and macOS. Its documentation and examples are designed to help you learn and use gtk-fortran and GTK.

You can ask support either in the Issues tab with the label "Support request" or in the [Fortran-lang Discourse](https://fortran-lang.discourse.group/).

<img src="gtk-fortran_developing.png" alt="gtk-fortran developing" width="1024">

# In this documentation

|     |     |
| --- | --- |
| [[Tutorials]] <br> Get started with gtk-fortran <br> (install it, write your first application...) | [[How-to]] <br> Step by step guides <br> for common tasks |
| [[Explanation]] <br> Understand the workings of gtk-fortran | [[Reference]] <br> Technical information, APIs... |

# News
* 2025-04-25: **release of gtk-fortran 4.8.0, with interfaces to GTK 4.18 and GLib 2.84.**
* 2025-04-20: **release of gtk-fortran 3.24.49 with interfaces to the latests GTK 3.24.49 and GLib 2.84.1.** Includes the cfwrapper fixes of the 4.7.1 and 4.7.0 releases.
* 2025-03-04: release of gtk-fortran 4.7.1 which fixes the interfaces of 98 functions ([Issue #290](https://github.com/vmagnin/gtk-fortran/issues/290)).
* 2024-11-05: release of gtk-fortran 4.7.0, with interfaces to GTK 4.16 and GLib 2.82.
* 2024-05-08: exceptional release of gtk-fortran 3.24.41 with interfaces to the latest GTK 3.24.41, GLib 2.80.0, Cairo 1.18.0 and many things backported from gtk4 branch. It can now be used as a fpm dependency.
* 2024-04-19: release of gtk-fortran 4.6.0, with interfaces to GTK 4.14 and GLib 2.80. It also fixes a problem with the macOS linker and demonstrates in `examples/bazaar.f90` how you can play an audio file by using a GtkMediaStream.
* 2024-03-04: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/reaction_diffusion) has been added in the gtk-fortran-extra repository (MIT license). It uses the [ForColormap](https://github.com/vmagnin/forcolormap) library and creates a movie with Turing patterns, displayed with various colormaps.
* 2023-05-11: a few short [[video tutorials|Tutorial videos]] are available.
* 2023-04-22: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/saville_code) has been added in the gtk-fortran-extra repository (MIT license). It is a gtk-fortran application to encode a text using Peter Saville's color code.
* 2023-04-04: a new [[How to hack the cfwrapper]] for people wanting to try it with other C libraries.
* 2022-05-30: a [new example](https://github.com/vmagnin/gtk-fortran-extra/tree/main/parallel_app) has been added in the gtk-fortran-extra repository (MIT license). It demonstrates how you can use modern Fortran parallel features (coarrays, events, teams, collective routines) with gtk-fortran. It computes a Buddhabrot.

# Citing gtk-fortran

You can acknowledge the use of gtk-fortran by citing this paper:

> Vincent Magnin, James Tappin, Jens Hunger, Jerry De Lisle, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109

# Star History

[![Star History Chart](https://api.star-history.com/svg?repos=vmagnin/gtk-fortran&type=Date)](https://star-history.com/#vmagnin/gtk-fortran&Date)
