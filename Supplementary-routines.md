## Gtk-fortran High Level API


### Supplementary material

This module contains some supplementary material useful for writing GTK
programs in Fortran. The functions are not listed in the 
gtk-fortran-index.csv file.

These are mostly definitions that are not (currenty) extracted by the
automatic tools. There are also some character conversion routines.


####  Gtype
 The various Gtype definitions from the gtype.h file. 


####  Iterators and Gvalues
 These structures are always allocated in the calling program, rather
 than being declared as pointers and leaving GTK to allocate them.

 * GtkTreeIter, Iterator for TreeView widgets
 * GtkTextIter, Iterator for TextView widgets
 * GValue, A value container.


####  GTK_STOCK
 Stock button and icon names extracted from gtk/gtkstock.h
 N.B. GTK_STOCK_ADD clashes with the routine gtk_stock_add and is therefore
 omitted.

#### clear_gtktreeiter

      subroutine clear_gtktreeiter(iter)
 Clear a tree iterator

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ITER </td><td>  gtktreeiter </td><td>  required </td><td>  The iterator to clear
</table>

#### clear_gvalue

      subroutine clear_gvalue(gval)
 Clear a GValue

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GVAL </td><td>  gvalue </td><td>  required </td><td>  The GValue to clear.
</table>

#### convert_c_string_scalar

    subroutine convert_c_string_scalar(textptr, f_string, status)
 Convert a null-terminated c-string to  a fortran string

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TEXTPTR </td><td>  string </td><td>  required </td><td>   The C string to be converted.

</td>
</tr>
<tr><td> F_STRING </td><td>  f_string </td><td>  required </td><td>  A Scalar Fortran string.

</td>
</tr>
<tr><td> STATUS </td><td>  integer </td><td>  optional </td><td>  Is set to -1 if the Fortran string
 		is too short.
</td>
</tr></table>

Usually called via the convert_c_string generic interface.


<h4>convert_c_string_array</h4>

    subroutine convert_c_string_array(textptr, f_string, status)
 Convert a null-terminated LF-separated c-string into a fortran
 string array

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TEXTPTR </td><td>  string </td><td>  required </td><td>   The C string to be converted.

</td>
</tr>
<tr><td> F_STRING </td><td>  f_string() </td><td>  required </td><td>  A Fortran string array.

</td>
</tr>
<tr><td> STATUS </td><td>  integer </td><td>  optional </td><td>  Is set to -1 if the Fortran string
 		is too short for any line.
</td>
</tr></table>
Usually called via the convert_c_string generic interface.

<h4>convert_c_string_scalar_cptr</h4>

    subroutine convert_c_string_scalar_cptr(ctext, clen, f_string, status)
 Convert a null-terminated c-string to  a fortran string

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CTEXT </td><td>  c_ptr </td><td>  required </td><td>   A C poiner to string to be converted.

</td>
</tr>
<tr><td> CLEN </td><td>  c_int </td><td>  required </td><td>  The length of the string (or of the Fortran
 		string if the C-string is of unknow length,=.

</td>
</tr>
<tr><td> F_STRING </td><td>  f_string </td><td>  required </td><td>  A Scalar Fortran string.

</td>
</tr>
<tr><td> STATUS </td><td>  integer </td><td>  optional </td><td>  Is set to -1 if the Fortran string
 		is too short.
</td>
</tr></table>
Usually called via the convert_c_string generic interface.

<h4>convert_c_string_array_cptr</h4>

    subroutine convert_c_string_array_cptr(ctext, clen, f_string, status)
 Convert a null-terminated LF-separated c-string into a fortran
 string array
<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CTEXT </td><td>  c_ptr </td><td>  required </td><td>   A C poiner to string to be converted.

</td>
</tr>
<tr><td> CLEN </td><td>  c_int </td><td>  required </td><td>  The length of the string (or of the Fortran
 		string if the C-string is of unknow length,=.

</td>
</tr>
<tr><td> F_STRING </td><td>  f_string() </td><td>  required </td><td>  A  Fortran string. array

</td>
</tr>
<tr><td> STATUS </td><td>  integer </td><td>  optional </td><td>  Is set to -1 if the Fortran string
 		is too short for any of the lines.
</td>
</tr></table>

Usually called via the convert_c_string generic interface.

<h4>convert_f_string</h4>

    subroutine convert_f_string(f_string, textptr, length)
 Convert a fortran string array into a null-terminated, LF_separated
 c-string

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> F_STRING </td><td>  f_string </td><td>  required </td><td>  The fortran string to convert

</td>
</tr>
<tr><td> TEXTPR </td><td>  string </td><td>  required </td><td>  A C tyoe string, (allocatable).

</td>
</tr>
<tr><td> LENGTH </td><td>  c_int </td><td>  optional </td><td>  The lenght of the generated c string.
</table>
