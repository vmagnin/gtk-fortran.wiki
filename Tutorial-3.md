# How to write a program also usable without GUI

This tutorial is available in the https://github.com/vmagnin/gtk-fortran-extra repository. See its `README.md` file.

## In a few words
These gtk-fortran applications demonstrate how you can write an application that can work both with a GTK 4 graphical user interface (GUI) and as a simple command line executable. You can therefore enjoy your graphical application on your machine, and launch it on a machine where gtk-fortran is not installed, or launch it on a distant machine via an ssh connection. You may also want to run a long computation without its GUI to reach full speed, as there can be some performance impediment when you draw heavily on screen.

These examples are under MIT license (contrarily to the gtk-fortran repository which is under GPL), so you can begin working on your own gtk-fortran application without worrying about license problems. You can pick an app and adapt it to your own needs.

## Screenshots of the GUI of those examples

![](https://github.com/vmagnin/gtk-fortran-extra/raw/main/screenshots/my_fast_app.png)

![](https://github.com/vmagnin/gtk-fortran-extra/raw/main/screenshots/my_long_app.png)
