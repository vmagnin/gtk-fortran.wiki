If you really do not want to install CMake, you can alternatively use the `src/alt_build_test.sh` bash script to compile and run all the gtk-fortran files and all examples, using gfortran by default (to use another compiler, use the following syntax: `GFC='mycompiler' ./alt_build_test.sh`). This script was tested in Ubuntu, but you may have to adapt it to your distribution.

And if you know which gtk-fortran files are needed, you can also simply compile and run each example as follow, from the `src/ directory`:
```bash
$ gfortran glib-auto.f90 cairo-auto.f90 gdk-auto.f90 gdk-pixbuf-auto.f90 gtk.f90 ../examples/julia_pixbuf.f90 $(pkg-config --cflags --libs gtk+-3.0)
$ ./a.out
```
For GTK 4, it's `--libs gtk4`