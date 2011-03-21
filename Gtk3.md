I installed Ubuntu 11.04 alpha 3 on a 32 bits Pentium III 866 MHz. It comes with GTK+ 2.24.3 by default. You can install GTK+ 3.0.3:
```sudo apt-get install libgtk-3-dev```
A new directory gtk-3.0 appears in /usr/include.

The gfortran 4.5.2 available in Ubuntu 11.04 has still the bug preventing us from compiling gtk-fortran. So I downloaded and decompressed the last build gfortran-4.6-20110318-linux-i686.tar.gz (gfortran 4.7.0 experimental). The compiler is in /usr/local/gfortran/bin.