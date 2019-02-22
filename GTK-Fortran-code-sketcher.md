The gtk-fortran code sketcher gtkf-sketcher aims to be a tool for [rapid application development (RAD)](http://en.wikipedia.org/wiki/Rapid_application_development) and is inspired by the Freebasic code sketcher [GTKtobac2](http://www.freebasic-portal.de/downloads/ressourcencompiler/gtktobac2-2-0-131.html). It can be used to generate/update Fortran source code for an existing Glade3 GUI-XML file via the GTK / Fortran binding gtk-fortran to implement cross-platform GUI widgets.

## Working principle
The design of the GUI can be completely accomplished using the UI Designer [Glade3](http://glade.gnome.org/), where the GUI is saved as an GktBuilder XML-file. gtkf-sketcher can load and analyze this file and generates cross platform Fortran source code to show and handle the GUI-widgets.

## How to use
(TODO)