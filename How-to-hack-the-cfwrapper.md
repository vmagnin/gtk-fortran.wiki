# How to hack the cfwrapper

This guide shows you how to hack the gtk-fortran cfwrapper to try generating interfaces for other C libraries. Maybe in the future I could try to make the cfwrapper more general, but this is hypothetic.

## Requirements

This was tested in a Linux Ubuntu system and should work with other Unix-like systems. Although Python 3 is cross-platform, I have not tried the cfwrapper script on Windows and you may encounter for example directory paths problems.

## Steps

### Prepare the directories and files

If you have a GitHub account, just clone the gtk-fortran repository and go into the cfwrapper directory:

```bash
$ git clone git@github.com:vmagnin/gtk-fortran.git
$ cd gtk-fortran/src/cfwrapper/
```

In a Unix-like system, the header files `.h` of the C libraries are generally in a subdirectory in the `/usr/include/` directory. But you can also make a subdirectory `other/` in the directory of the wrapper and put your header files there.

### Edit the Python files

In `cfwrapper.py`, the paths of the directories to explore are stored in a dictionary with the name of the corresponding Fortran interfaces files. Look for the `PATH_DICT` initialization in the first half of the file, add the path of the directory containing your `.h` files and the name of the Fortran file to generate. And comment with a `#` the directories of the GTK 4 libraries:

```Python
PATH_DICT = OrderedDict([("./other", "interfaces-auto.f90")])
    # ("/usr/include/cairo", "cairo-auto.f90"),
    # ("/usr/include/gdk-pixbuf-2.0", "gdk-pixbuf-auto.f90"),
    # ("/usr/include/glib-2.0", "glib-auto.f90")])
# Version specific libraries:
if GTK_VERSION == "gtk4":
    GTKENUMS_FILE = "gtkenums-auto.in"
    # PATH_DICT.update([
    #     ("/usr/include/gtk-4.0/gdk", "gdk-auto.f90"),
    #     ("/usr/include/gtk-4.0/gsk", "gsk-auto.f90"),
    #     ("/usr/include/gtk-4.0/gtk", "gtk-auto.in"),
    #     ("/usr/include/gtk-4.0/unix-print", "unix-print-auto.f90"),
    #     ("/usr/include/graphene-1.0", "graphene-auto.f90")])
elif GTK_VERSION == "gtk3":
    GTKENUMS_FILE = "gtkenums-auto.f90"
    PATH_DICT.update([
        ("/usr/include/atk-1.0", "atk-auto.f90"),
        ("/usr/include/gtk-3.0/gdk", "gdk-auto.f90"),
        ("/usr/include/gtk-3.0/gtk", "gtk-auto.f90"),
        ("/usr/include/gtk-3.0/unix-print", "unix-print-auto.f90")])
elif GTK_VERSION == "gtk2":
    GTKENUMS_FILE = "gtkenums-auto.f90"
    PATH_DICT.update([
        ("/usr/include/atk-1.0", "atk-auto.f90"),
        ("/usr/include/gtk-2.0/gdk", "gdk-auto.f90"),
        ("/usr/include/gtk-2.0/gtk", "gtk-auto.f90")])
#PATH_DICT.update([("/usr/include/pango-1.0", "pango-auto.f90")])
```

### Launch the cfwrapper

The `-g` and `-v` options are compulsory, so let's fool the wrapper:

```bash
$ ./cfwrapper.py -g 4 -v 0.0.0
 Pass 1: looking for enumerators, funptr and derived types...
 Pass 2: looking for C functions... 
./other                          =>  interfaces-auto.f90      13683 bytes

Extracting GDK events for gtk-1-fortran
Failed to open /usr/include/gtk-1.0/gdk/gdktypes.h:No such file or directory

=== Statistics (ready to paste in the Status wiki page) ===

## gtk-fortran 0.0.0, GTK 4.8.1, GLib 2.74.3, Ubuntu 22.10 x86_64, Python 3.10.7
vmagnin, Tue, 04 Apr 2023 08:39:16 +0000
* nb_files scanned =             1
* nb_generated_interfaces =     39
* nb_deprecated_functions =      0
* nb_type_errors =               0
* nb_errors (others) =           0
* nb_lines treated =            57
* nb_variadic functions =        0
* nb_enumerators =               0
* nb_win32_utf8 =                0
* Number of types =             61
* Number of funptr types =       0
* Computing time: 0.51 s
* SHA1:  24ddfb81effb51e1d1d56e675aca6a856efd05ec
 >>>>>> SHA 1 HAS BEEN MODIFIED ! It was  7af3cd0e3635b10161be4115554897f83ee7d9f9  <<<<<< 


 Used types: ['c_char', 'c_int', 'c_ptr', 'c_double']
```

The generated `interfaces-auto.f90` is in the parent directory `src/`. The potential enums will be in `gtkenums-auto.in` and the list of the generated interfaces is in `gtk-fortran-index.csv`.

### Verify and test

Disclaimer of Warranty: don't trust blindly the cfwrapper, you are the developer. Look at your interfaces: do they look OK? Are there missing interfaces?

Copy the Fortran module into your project and test some of its functions.

Don't forget to remove the header of the Fortran file and feel free to distribute it with any license. Acknowledging you used the cfwrapper is of course welcomed :-)

## Issues

Fortranauts: "Okay, Houston, we've had a problem here"

Houston: "Well, it's just a hack, don't expect full support dudes!"

Fortranauts: "...?"

More seriously, if you have a problem, you can post an Issue here or in the [Fortran Discourse](https://fortran-lang.discourse.group/). I will try to guide you and help if possible.

If your header files are "clean" (no C preprocessor directives and macros, just standard C types...), you can expect a good result and maybe a perfect one!

If a C data type is not recognized, the prototype will be discarded. Edit the file `scan_types_and_enums.py`. At its top you will find a dictionary containing the Fortran type and its KIND for each C type:

```Python
TYPES_DICT = {
        "int":("integer(c_int)", "c_int"),
        "gint":("integer(c_int)", "c_int"),
        "guint":("integer(c_int)", "c_int"),
```
Just add the missing type following the same model and relaunch the cfwrapper.

If your header files are full of C preprocessor directives and macros, you could have more difficulties. You may have to hack the regular expressions of the cfwrapper, especially in `cleaning.py` which is removing comments and preprocessor stuff in the header files, and `analyze.py` which is analyzing the C prototypes.


## Other tricks

If for any reason you prefer that the Fortran interfaces have not exactly the same names as the C functions, you can for example add a suffix (let's say `_w`) by editing `analyze.py` and following this diff:

```diff
-    first_line = 0*TAB + f_procedure + f_name + "(" + args_list + ") bind(c)"
+    first_line = 0*TAB + f_procedure + f_name+"_w" + "(" + args_list + ') bind(c, name="'+f_name+'")'
```

```diff
-        interface3 += 1*TAB + returned_type + " :: " + f_name + "\n"
+        interface3 += 1*TAB + returned_type + " :: " + f_name+"_w" + "\n"
```
