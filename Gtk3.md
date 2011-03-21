I installed Ubuntu 11.04 alpha 3 on a 32 bits Pentium III 866 MHz. It comes with GTK+ 2.24.3 by default. You need to install the development files of GTK+ 2 and libmpfr1ldbl. You can also install GTK+ 3.0.3:
```
sudo apt-get install libgtk-3-dev libgtk2.0-dev libmpfr1ldbl
```
A new directory gtk-3.0 appears in /usr/include.

The gfortran 4.5.2 available in Ubuntu 11.04 has still the bug preventing us from compiling gtk-fortran. So I downloaded and decompressed the last build gfortran-4.6-20110318-linux-i686.tar.gz (gfortran 4.7.0 experimental). The compiler is in /usr/local/gfortran/bin. I created a link:
```
sudo ln -s /usr/local/gfortran/bin/gfortran /usr/local/bin/gfortran
```

A bug in binutils prevents ld to find crt1.o and crti.o: 
[https://bugs.launchpad.net/ubuntu/+source/binutils/+bug/738098]
You can solve the problem by founding the directory of these files:
```
find / -name crt1.o
```
then adding the following lines in your .bashrc file (here crt1.o was found in /usr/lib/i386-linux-gnu):
```
LIBRARY_PATH=/usr/lib/i386-linux-gnu:$LIBRARY_PATH
export LIBRARY_PATH
```

#GTK+ 2.24 test
I then compile the examples, using the gtk-auto.f90 and gtkenums-auto.f90 files generated with GTK+ 2.22:
```
/usr/local/bin/gfortran gtk.f90 ../examples/bazaar.f90 `pkg-config --cflags --libs gtk+-2.0`
```
They run without problem with GTK+ 2.24.3. This is not surprising since minor versions only add new functions or widgets, without removing deprecated functions.

#GTK+ 3.0.3 test
I compiled the examples, using the gtk-auto.f90 and gtkenums-auto.f90 files generated with GTK+ 2.22:
```
/usr/local/bin/gfortran gtk.f90 ../examples/bazaar.f90 `pkg-config --cflags --libs gtk+-3.0`
```
They run without problem with GTK+ 3.0.3, 
mandelbrot.f90. This is not surprising since mandelbrot.f90 uses GDK functions that were noted as deprecated functions in GTK+ 2. The mandelbrot_pixbuf.f90 example runs without problem.

OK:
menu.f90
gtkhello2.f90
notebooks.f90
tests.f90
