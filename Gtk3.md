Back to [[Home]]

Ubuntu 11.04 comes with GTK+ 2.24.4 by default. To use gtk-fortran you need to install the development files of GTK+ 2 and libmpfr1ldbl. But you can also install in parallel GTK+ 3.0.8 (needs the canberra library):
```bash
sudo apt-get install libgtk2.0-dev libmpfr1ldbl libgtk-3-dev libcanberra-gtk3-module
```

A new directory gtk-3.0 appears in /usr/include.

The gfortran 4.5.2 available in Ubuntu 11.04 has still the bug preventing us from compiling gtk-fortran. So we downloaded and decompressed the last build gfortran-4.6-20110318-linux-i686.tar.gz (gfortran 4.7.0 experimental). The compiler is in /usr/local/gfortran/bin. We created a link:
```bash
sudo ln -s /usr/local/gfortran/bin/gfortran /usr/local/bin/gfortran
```

A bug (perhaps now solved) in binutils prevented ld to find crt1.o and crti.o: 
[[https://bugs.launchpad.net/ubuntu/+source/binutils/+bug/738098]]
You can solve the problem by founding the directory of these files:
```bash
find / -name crt1.o
```
then adding the following lines in your .bashrc file (here crt1.o was found in /usr/lib/i386-linux-gnu):
```bash
LIBRARY_PATH=/usr/lib/i386-linux-gnu:$LIBRARY_PATH
export LIBRARY_PATH
```

# gtk3 branch status (GTK+ 3.0.8)
##Useful links for migrating
* [Index of deprecated symbols](http://developer.gnome.org/gtk3/stable/api-index-deprecated.html)
* [Index of new symbols](http://developer.gnome.org/gtk3/stable/api-index-3-0.html)
* [Migrating from previous versions of GTK+](http://developer.gnome.org/gtk3/stable/migrating.html)
  
##Test 
We compiled the library and the examples using test.sh. Everything is now running !

* gtkhello2.f90, tests.f90, gtkbuilder.f90, gtkbuilder2.f90, list_demo.f90: no problem.

* menu.f90: it runs, but "undefined symbol: menu_proxy_module_load" messages. A problem due to appmenu-gtk ?
```bash
'menu_proxy_module_load': ./menu.f90.out: undefined symbol: menu_proxy_module_load
(menu.f90.out:1788): Gtk-WARNING **: Failed to load type module: (null)
```
* notebooks.f90: it now runs. 'gtk_notebook_get_group' and 'gtk_notebook_set_group' deprecated since 2.24. Same message "menu_proxy_module_load" than with menu.f90 and hl_menu.f90.

* gtk-hl.f90: it now runs. 'gtk_box_pack_start_defaults' deprecated since 2.14, 'gtk_object_destroy' deprecated since 2.24, 'gtk_progress_bar_set_orientation' is deprecated (see [GtkProgressBar orientation](http://developer.gnome.org/gtk3/stable/ch25s02.html#id1543181) for solution).

* mandelbrot.f90: removed from the gtk3 branch because GdkDraw has been removed from GTK+ 3.0. Replaced by mandelbrot_pixbuf.f90.

* bazaar.f90 : it now runs. 'gtk_about_dialog_set_name' has been replaced by 'gtk_about_dialog_set_program_name'.

* cairo-basics.f90, mandelbrot_pixbuf.f90: it now runs. See [[http://developer.gnome.org/gtk3/stable/ch25s02.html#id1574386]].: 'The GtkWidget "expose-event" signal has been replaced by a new "draw" signal, which takes a cairo_t instead of an expose event.' See also [[http://mkestner.blogspot.com/search?updated-min=2011-01-01T00%3A00%3A00-06%3A00&updated-max=2012-01-01T00%3A00%3A00-06%3A00&max-results=3]].

```bash
(cairo-basics.f90.out:1783): GLib-GObject-WARNING **: /build/buildd/glib2.0-2.28.4/./gobject/gsignal.c:2275: signal `expose-event' is invalid for instance `0x9056008'
```

#Python script test
It runs without problem with the new default python interpreter (2.7.1 instead of 2.6.6).

## GTK+ 2.24.4 (master branch)
cfwrapper.py generates 8811 interfaces.

## GTK+ 3.0.8 (gtk3 branch)
cfwrapper.py generates 8466 interfaces.

Back to [[Home]]