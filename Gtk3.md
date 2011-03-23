We installed Ubuntu 11.04 alpha 3 on a 32 bits Pentium III 866 MHz. It comes with GTK+ 2.24.3 by default. You need to install the development files of GTK+ 2 and libmpfr1ldbl. You can also install GTK+ 3.0.3 (which needs canberra):
```bash
sudo apt-get install libgtk2.0-dev libmpfr1ldbl libgtk-3-dev libcanberra-gtk3-module
```

A new directory gtk-3.0 appears in /usr/include.

The gfortran 4.5.2 available in Ubuntu 11.04 has still the bug preventing us from compiling gtk-fortran. So we downloaded and decompressed the last build gfortran-4.6-20110318-linux-i686.tar.gz (gfortran 4.7.0 experimental). The compiler is in /usr/local/gfortran/bin. We created a link:
```bash
sudo ln -s /usr/local/gfortran/bin/gfortran /usr/local/bin/gfortran
```

A bug in binutils prevents ld to find crt1.o and crti.o: 
[https://bugs.launchpad.net/ubuntu/+source/binutils/+bug/738098]
You can solve the problem by founding the directory of these files:
```bash
find / -name crt1.o
```
then adding the following lines in your .bashrc file (here crt1.o was found in /usr/lib/i386-linux-gnu):
```bash
LIBRARY_PATH=/usr/lib/i386-linux-gnu:$LIBRARY_PATH
export LIBRARY_PATH
```

#GTK+ 2.24.3 test
We can compile the examples, using the gtk-auto.f90 and gtkenums-auto.f90 files generated with GTK+ 2.22:
```bash
/usr/local/bin/gfortran gtk.f90 ../examples/bazaar.f90 `pkg-config --cflags --libs gtk+-2.0`
```
They run without problem with GTK+ 2.24.3. This is not surprising since minor versions only add new functions or widgets, without removing deprecated functions.

#GTK+ 3.0.3 test
We compiled the examples, using the gtk-auto.f90 and gtkenums-auto.f90 files generated with GTK+ 2.22:
```bash
/usr/local/bin/gfortran gtk.f90 ../examples/bazaar.f90 `pkg-config --cflags --libs gtk+-3.0`
```
And we ran them with GTK+ 3.0.3: 

mandelbrot.f90: linking error, but this is not surprising since mandelbrot.f90 uses GDK functions that were noted as deprecated functions in GTK+ 2 and were thus removed from GTK+3.

cairo-basics.f90, mandelbrot_pixbuf.f90: expose-event signal problem. See [[http://library.gnome.org/devel/gtk/unstable/ch25s02.html]].: 'The GtkWidget "expose-event" signal has been replaced by a new "draw" signal, which takes a cairo_t instead of an expose event.' See also [[http://mkestner.blogspot.com/search?updated-min=2011-01-01T00%3A00%3A00-06%3A00&updated-max=2012-01-01T00%3A00%3A00-06%3A00&max-results=3]].

```bash
(cairo-basics.f90.out:1783): GLib-GObject-WARNING **: /build/buildd/glib2.0-2.28.4/./gobject/gsignal.c:2275: signal `expose-event' is invalid for instance `0x9056008'
```

menu.f90: it works, but "undefined symbol: menu_proxy_module_load" messages. A problem due to appmenu-gtk ?
```bash
'menu_proxy_module_load': ./menu.f90.out: undefined symbol: menu_proxy_module_load
(menu.f90.out:1788): Gtk-WARNING **: Failed to load type module: (null)
```

gtkhello2.f90: no problem.

notebooks.f90: ok, but there is still a problem with the group name (also in GTK+ 2.22 and 2.24).

tests.f90: no problem.

#Python script test
It runs without problem with the new default python interpreter (2.7.1 instead of 2.6.6).

## GTK+ 2.24.3
cfwrapper.py generates 8809 interfaces. When compiling and running the examples with the new gtk-auto.f90 the problems are the same than above, except that we shall remove from notebooks.f90 the interfaces of gtk_notebook_set_group_name and gtk_notebook_get_group_name which are now automatically generated.

## GTK+ 3.0.3
In the PATH_DICT dictionary, we just need to replace "gtk-2.0" by "gtk-3.0". cfwrapper.py then generates 8472 interfaces. When compiling and running the examples with the new gtk-auto.f90 the problems are the same than above, except that we shall remove from notebooks.f90 the interfaces of gtk_notebook_set_group_name and gtk_notebook_get_group_name which are now automatically generated.