GTK 3.0 was released in 2011 and GTK 4.0 could be released in 2019. The development of GTK 2.0 is stopped.

# Advices for migrating to GTK 3.0
If you still use GTK 2, for your applications to be 3.0 ready, avoid using deprecated functions, for example gdk_draw functions (use Cairo and GdkPixbuf functions instead for vectorial drawing and pixel drawing).

* [Index of deprecated symbols](http://developer.gnome.org/gtk3/stable/api-index-deprecated.html)
* [Index of new symbols](http://developer.gnome.org/gtk3/stable/api-index-3-0.html)
* [Migrating from previous versions of GTK](http://developer.gnome.org/gtk3/stable/migrating.html)
  
# Problems fixed when migrating gtk-fortran to GTK 3.0:

* gtkhello2.f90, tests.f90, gtkbuilder.f90, gtkbuilder2.f90, list_demo.f90: no problem.

* menu.f90: "undefined symbol: menu_proxy_module_load" messages. These messages disappeared after installation of [appmenu-gtk3 0.3.0](http://packages.ubuntu.com/oneiric/appmenu-gtk3):
```bash
'menu_proxy_module_load': ./menu.f90.out: undefined symbol: menu_proxy_module_load
(menu.f90.out:1788): Gtk-WARNING **: Failed to load type module: (null)
```
* notebooks.f90: 'gtk_notebook_get_group' and 'gtk_notebook_set_group' deprecated since 2.24. Same message "menu_proxy_module_load" than with menu.f90 and hl_menu.f90.

* gtk-hl.f90: 'gtk_box_pack_start_defaults' deprecated since 2.14, 'gtk_object_destroy' deprecated since 2.24, 'gtk_progress_bar_set_orientation' is deprecated (see [GtkProgressBar orientation](http://developer.gnome.org/gtk3/stable/ch25s02.html#id1543181) for solution).

* mandelbrot.f90: removed from the gtk3 branch because GdkDraw has been removed from GTK 3.0. Replaced by mandelbrot_pixbuf.f90.

* bazaar.f90 : 'gtk_about_dialog_set_name' has been replaced by 'gtk_about_dialog_set_program_name'.

* cairo-basics.f90, mandelbrot_pixbuf.f90: See [[http://developer.gnome.org/gtk3/stable/ch25s02.html#id1574386]].: 'The GtkWidget "expose-event" signal has been replaced by a new "draw" signal, which takes a cairo_t instead of an expose event.' See also [[http://mkestner.blogspot.com/search?updated-min=2011-01-01T00%3A00%3A00-06%3A00&updated-max=2012-01-01T00%3A00%3A00-06%3A00&max-results=3]].

```bash
(cairo-basics.f90.out:1783): GLib-GObject-WARNING **: /build/buildd/glib2.0-2.28.4/./gobject/gsignal.c:2275: signal `expose-event' is invalid for instance `0x9056008'
```

Back to [[Home]]