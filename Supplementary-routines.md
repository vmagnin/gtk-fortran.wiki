# gtk-fortran High Level API


## Supplementary material
 This module contains some supplementary material useful for writing GTK
 programs in Fortran.  The functions are not listed in the
 gtk-fortran-index.csv file.

 These are mostly definitions that are not (currenty) extracted by the
 automatic tools. There are also some character conversion routines.

```fortran
module gtk_sup
```


 The definitions in this supplementary module are ones that are not (yet)
  automatically extracted from the GTK headers.

 Currently it contains:
 * GTYPE: Definitions of the integer length and the values for each type.
 * GtkTreeIter: Type definition.
 * GValue: Pseudo type definition.
 * GtkTextIter: Type definition.
 * GError: Type definition.

### Gtype
 The various Gtype definitions from the gtype.h file.


### Iterators and Gvalues
 These structures are always allocated in the calling program, rather
 than being declared as pointers and leaving GTK to allocate them.

 * GtkTreeIter, Iterator for TreeView widgets
 * GtkTextIter, Iterator for TextView widgets
 * GValue, A value container.


### GError
 GError is a transparent structure that returns error information.



###  clear_gtktreeiter

```fortran
  subroutine clear_gtktreeiter(iter)
    type(gtktreeiter), intent(inout) :: iter
```

 Clear a tree iterator


Argument | Type | Required? | Description
---------|------|-----------|------------
 ITER |  gtktreeiter |  required |  The iterator to clear


###  clear_gvalue

```fortran
  subroutine clear_gvalue(gval)
    type(gvalue), intent(inout) :: gval
```

 Clear a GValue


Argument | Type | Required? | Description
---------|------|-----------|------------
 GVAL |  gvalue |  required |  The GValue to clear.


###  convert_c_string_scalar

```fortran
  subroutine convert_c_string_scalar(textptr, f_string, status)
    character(kind=c_char), dimension(:), intent(in) :: textptr
    character(len=*), intent(out) :: f_string
    integer(c_int), intent(out), optional :: status
```

 Convert a null-terminated c-string to  a fortran string


Argument | Type | Required? | Description
---------|------|-----------|------------
 TEXTPTR |  string |  required |   The C string to be converted.
 F_STRING |  f_string |  required |  A Scalar Fortran string.
 STATUS |  integer |  optional |  Is set to -1 if the Fortran string is too short.

 Usually called via the convert_c_string generic interface.


###  convert_c_string_array

```fortran
  subroutine convert_c_string_array(textptr, f_string, status)
    character(kind=c_char), dimension(:), intent(in) :: textptr
    character(len=*), intent(out), dimension(:), allocatable :: f_string
    integer, intent(out), optional :: status
```

 Convert a null-terminated LF-separated c-string into a fortran
 string array


Argument | Type | Required? | Description
---------|------|-----------|------------
 TEXTPTR |  string |  required |   The C string to be converted.
 F_STRING |  f_string() |  required |  A Fortran string array.
 STATUS |  integer |  optional |  Is set to -1 if the Fortran string is too short for any line.

 Usually called via the convert_c_string generic interface.


###  convert_c_string_scalar_cptr

```fortran
  subroutine convert_c_string_scalar_cptr(ctext, f_string, status)
    type(c_ptr), intent(in) :: ctext
    character(len=*), intent(out) :: f_string
    integer, intent(out), optional :: status
```

 Convert a null-terminated c-string to  a fortran string


Argument | Type | Required? | Description
---------|------|-----------|------------
 CTEXT |  c_ptr |  required |   A C poiner to string to be converted.
 F_STRING |  f_string |  required |  A Scalar Fortran string.
 STATUS |  integer |  optional |  Is set to -1 if the Fortran string is too short.

 Usually called via the convert_c_string generic interface.


###  convert_c_string_array_cptr

```fortran
  subroutine convert_c_string_array_cptr(ctext, f_string, status)
    type(c_ptr), intent(in) :: ctext
    character(len=*), intent(out), dimension(:), allocatable :: f_string
    integer, intent(out), optional :: status
```

 Convert a null-terminated LF-separated c-string into a fortran
 string array


Argument | Type | Required? | Description
---------|------|-----------|------------
 CTEXT |  c_ptr |  required |   A C poiner to string to be converted.
 F_STRING |  f_string() |  required |  A  Fortran string. array
 STATUS |  integer |  optional |  Is set to -1 if the Fortran string is too short for any of the lines.

 Usually called via the convert_c_string generic interface.


###  convert_f_string_a

```fortran
  subroutine convert_f_string_a(f_string, textptr, length)
    character(len=*), intent(in), dimension(:) :: f_string
    character(kind=c_char), dimension(:), intent(out), allocatable :: textptr
    integer(c_int), intent(out), optional :: length
```

 Convert a fortran string array into a null-terminated, LF_separated
 c-string


Argument | Type | Required? | Description
---------|------|-----------|------------
 F_STRING |  f_string |  required |  The fortran string to convert
 TEXTPR |  string |  required |  A C type string, (allocatable).
 LENGTH |  c_int |  optional |  The length of the generated c string.


###  convert_f_string_s

```fortran
  subroutine convert_f_string_s(f_string, textptr, length)
    character(len=*), intent(in) :: f_string
    character(kind=c_char), dimension(:), intent(out), allocatable :: textptr
    integer(c_int), intent(out), optional :: length
```

 Convert a fortran string into a null-terminated c-string


Argument | Type | Required? | Description
---------|------|-----------|------------
 F_STRING |  f_string |  required |  The fortran string to convert
 TEXTPR |  string |  required |  A C type string, (allocatable).
 LENGTH |  c_int |  optional |  The length of the generated c string.


###  c_f_logical

```fortran
  function c_f_logical(cbool)
    logical :: c_f_logical
    integer(c_int), intent(in) :: cbool
```

 Convert a gboolean to a Fortran logical


Argument | Type | Required? | Description
---------|------|-----------|------------
 CBOOL |  boolean |  required |  The Gboolean to convert.


###  f_c_logical4

```fortran
  function f_c_logical4(flog)
    integer(c_int) :: f_c_logical4
    logical, intent(in) :: flog
```

 Convert a Fortran default logical to a gboolean


Argument | Type | Required? | Description
---------|------|-----------|------------
 FLOG |  logical |  required |  The fortran logical to convert.

 Usually accessed via the generic f_c_logical interface


###  f_c_logical1

```fortran
  function f_c_logical1(flog)
    integer(c_int) :: f_c_logical1
    logical(1), intent(in) :: flog
```

 Convert a Fortran 1-byte logical to a gboolean


Argument | Type | Required? | Description
---------|------|-----------|------------
 FLOG |  logical*1 |  required |  The fortran logical to convert.

 Usually accessed via the generic f_c_logical interface


###  is_UNIX_OS

```fortran
  function is_UNIX_OS()
    use g, only: g_get_current_dir
    logical :: is_UNIX_OS
    character(len=512) :: path
```

 Returns .true. if the OS is of the UNIX type. On a Windows system, it
 will return .false. because an absolute path can not begin by a slash.
