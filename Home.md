[[logo-gtk-fortran.png]]

![CI](https://github.com/vmagnin/gtk-fortran/actions/workflows/main.yml/badge.svg)

The gtk-fortran project provides Fortran bindings to the [GTK](https://gtk.org/) collection of libraries (GTK, Cairo, GdkPixbuf, GLib...). It is cross-platform (Linux, macOS, BSD, Windows, Raspberry Pi) and licensed under the GNU GPLv3, with the GCC Runtime Library Exception 3.1, allowing its use in proprietary and other non-GPL applications (see [[Licenses]] for more details). The `main` branch, actively developed, is for GTK4, but a `gtk3` branch is also available.

With gtk-fortran you can build GTK graphical user interfaces (GUI), draw bitmaps, make vector graphics (on screen, in SVG files, PDF...) with [Cairo](https://www.cairographics.org/) and also integrate scientific plotting via its additional [PLplot](https://plplot.sourceforge.net/) interface. You can use the generalist [GLib](https://www.gtk.org/docs/architecture/glib/) library (regular expressions, hash, strings, hash tables, file utilities...). You can even play media files or embed OpenGL graphics.

The gtk-fortran library can either be built and installed with [CMake](https://cmake.org/) or be used as a [fpm](https://fpm.fortran-lang.org/) (Fortran Package Manager) dependency. It is also available on [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock) for Linux and macOS. Its documentation and examples are designed to help you learn and use gtk-fortran and GTK.

Three associated repositories offer additional gtk-fortran material under MIT License:
- [gtkzero_fpm](https://github.com/vmagnin/gtkzero_fpm) demonstrates how to use gtk-fortran as a fpm dependency.
- [gtk-fortran-extra](https://github.com/vmagnin/gtk-fortran-extra) offers more examples, especially concerning long scientific computations, parallel computation and use of the [ForColormap](https://github.com/vmagnin/forcolormap) project for scientific visualization.
- [gtk-fortran-ia](https://github.com/vmagnin/gtk-fortran-ai) hosts examples generated with AI tools and demonstrating other GTK widgets and the embedding of other graphical/plotting libraries.

You can ask support either here by opening an *Issue* (set the label "Support request") or in the [Fortran-lang Discourse](https://fortran-lang.discourse.group/).

<img src="gtk-fortran_developing.png" alt="gtk-fortran developing" width="1024">

# In this documentation

|     |     |
| --- | --- |
| [[Tutorials]] <br> Get started with gtk-fortran <br> (install it, write your first application...) | [[How-to]] <br> Step by step guides <br> for common tasks |
| [[Explanation]] <br> Understand the workings of gtk-fortran | [[Reference]] <br> Technical information, APIs... |

# News
* 2026-12-18: the new [gtk-fortran-ia](https://github.com/vmagnin/gtk-fortran-ai) companion repository hosts examples generated with AI tools and demonstrating other GTK widgets and the embedding of other graphical/plotting libraries.
* 2026-11-25: **release of [gtk-fortran 4.9.1](https://github.com/vmagnin/gtk-fortran/releases/tag/v4.9.1), which fixes several long term issues.** Interfaces to GTK 4.20 and GLib 2.86.
* 2026-11-03: gtk-fortran 4.9.0 is now available via [conda-forge](https://github.com/conda-forge/gtk-4-fortran-feedstock) for linux-64 and osx-64 platforms.
* 2025-04-20: **release of gtk-fortran 3.24.49** with interfaces to GTK 3.24.49 and GLib 2.84.1. Includes the cfwrapper fixes of the 4.7.1 and 4.7.0 releases.


# Citing gtk-fortran

You can acknowledge the use of gtk-fortran by citing this paper:

> Vincent Magnin, James Tappin, Jens Hunger, Jerry De Lisle, "gtk-fortran: a GTK+ binding to build Graphical User Interfaces in Fortran", _Journal of Open Source Software,_ 4(34), 1109, 12th January 2019, https://doi.org/10.21105/joss.01109

# Star History

[![Star History Chart](https://api.star-history.com/svg?repos=vmagnin/gtk-fortran&type=Date)](https://star-history.com/#vmagnin/gtk-fortran&Date)
