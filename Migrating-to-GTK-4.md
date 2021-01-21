GTK 4 is a major release, ten years after GTK 3. Some APIs disappeared and were replaced, the name or arguments of some functions changed, new APIs appeared... Depending on the complexity of your application, on the APIs used, migrating to GTK 4 can be more or less difficult. We present here some resources and advices that will be helpful:

- The official advices are here: [Migrating from GTK 3.x to GTK 4](https://developer.gnome.org/gtk4/stable/gtk-migrating-3-to-4.html)
- You can also look the GTK 4 issues in the gtk-fortran GitHub, where you will find the problems we had to solve to port the whole project to GTK 4.
- You can look at the differences in the project examples between the gtk3 and gtk4 branches, for example:
`$ git diff gtk3 gtk4 -- gtkhello.f90`
- You will also find some links toward interesting GTK 4 tutorials on our [[Tutorials]] page.

Note that you can install both the GTK 3 and 4 versions of gtk-fortran on your machine: the pkg-config names are `gtk-3-fortran` and `gtk-4-fortran`. After `sudo make install`, you can therefore compile your GTK 4 programs using:

```bash
$ gfortran gtkhello.f90 $(pkg-config --cflags --libs gtk-4-fortran)
```