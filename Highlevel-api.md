## GtkFortran High Level API


### Containers

```fortran
use gtk_hl_container
```
The high-level interface provides convenience interfaces for:
* Window, the gtk top-level window.
* Box, Horizontal and vertical boxes to pack widgets. This was added
  because the gtk_box_pack_start_defaults procedure is removed from GTK3.x
* Table, a grid layout of widgets
  Note that the weird convention where rows comes before columns in sizing
  tables, but X before Y in adding widgets follows the convention of
  GTK proper.
* Notebook, a tabbed container to pack widgets
* ScrolledWindow, a scrolled window into which to place another widget.

#### hl_gtk_window_new


```fortran
  function hl_gtk_window_new(title, destroy, delete_event, data_destroy, &
       & data_delete_event, border, wsize, sensitive, resizable, decorated, &
       & deletable, above, below, parent, accel_group, icon, icon_file,&
       & icon_name, modal) result(win)

    type(c_ptr) :: win
    character(kind=c_char), dimension(*), intent(in), optional :: title
    type(c_funptr), optional :: destroy, delete_event
    type(c_ptr), optional :: data_destroy, data_delete_event
    integer(kind=c_int), optional, intent(in) :: border
    integer(kind=c_int), optional, intent(in), dimension(2) :: wsize
    integer(kind=c_int), intent(in), optional :: sensitive, resizable, decorated
    integer(kind=c_int), intent(in), optional :: deletable, above, below
    type(c_ptr), intent(in), optional :: parent
    type(c_ptr), intent(out), optional :: accel_group
    type(c_ptr), intent(in), optional :: icon
    character(kind=c_char), dimension(*), intent(in), optional :: icon_name, &
         & icon_file
    integer(kind=c_int), intent(in), optional :: modal

```
 Higher-level interface to make a gtk_window


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TITLE </td><td>  String </td><td>  optional </td><td>  Title for the window

</td>
</tr>
<tr><td> DESTROY </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "destroy" signal

</td>
</tr>
<tr><td> DELETE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "delete-event" signal

</td>
</tr>
<tr><td> DATA_DESTROY </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the destroy
 		signal handler

</td>
</tr>
<tr><td> DATA_DELETE_EVENT </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the
 		delete_event signal handler

</td>
</tr>
<tr><td> BORDER </td><td>  integer </td><td>  optional </td><td>  Size of the window border

</td>
</tr>
<tr><td> WSIZE </td><td>  integer(2) </td><td>  optional </td><td>  Size of the window

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.

</td>
</tr>
<tr><td> RESIZABLE </td><td>  boolean </td><td>  optional </td><td>  Is the window resizable.

</td>
</tr>
<tr><td> DECORATED </td><td>  boolean </td><td>  optional </td><td>  Set FALSE to disable window decorations.

</td>
</tr>
<tr><td> DELETABLE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to remove the "delete" button.

</td>
</tr>
<tr><td> ABOVE </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to make the window stay on top of
 		others.

</td>
</tr>
<tr><td> BELOW </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to make the window stay below
 		others.

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  An optional parent window for the new window.

</td>
</tr>
<tr><td> ACCEL_GROUP </td><td>  c_ptr </td><td>  optional </td><td>  An accelerator group, used to add
 		accelerators to widgets within the window.

</td>
</tr>
<tr><td> ICON </td><td>  c_ptr </td><td>  optional  </td><td>  A GdkPixbuf containing the icon for the window.

</td>
</tr>
<tr><td> ICON_FILE </td><td>  String  </td><td>  optional  </td><td>  A file from which to read the icon for
 		the window.

</td>
</tr>
<tr><td> ICON_NAME </td><td>  String  </td><td>  optional  </td><td>  The name of a standard icon to use for
 		the window.

</td>
</tr>
<tr><td> MODAL </td><td>  boolean </td><td>  optional </td><td>  Set to true to make the window modal (only
 		meaningful if PARENT is also set).
</td>
</tr></table>

 Only one way of setting the icon should be given, if more than one
 is specified the priority is ICON, ICON_FILE, ICON_NAME.

#### hl_gtk_box_new


```fortran
  function hl_gtk_box_new(horizontal, homogeneous, spacing) result(box)

    type(c_ptr) :: box
    integer(kind=c_int), intent(in), optional :: horizontal, homogeneous
    integer(kind=c_int), intent(in), optional :: spacing

```
 Generic packing box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> HORIZONTAL </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to make a row box. FALSE or
		absent implies a column box.

</td>
</tr>
<tr><td> HOMOGENEOUS </td><td>  boolean </td><td>  optional </td><td>  If set to TRUE then all children are
 		the same size, FALSE or absent allows each widget to take its
 		natural size.

</td>
</tr>
<tr><td> SPACING </td><td>  c_int </td><td>  optional </td><td>  Set the space between children.
</td></tr></table>


#### hl_gtk_box_pack


```fortran
  subroutine hl_gtk_box_pack(box, child, expand, fill, padding, atend)

    type(c_ptr), intent(in) :: box, child
    integer(kind=c_int), intent(in), optional :: expand, fill
    integer(kind=c_int), intent(in), optional :: padding
    integer(kind=c_int), intent(in), optional :: atend

```
 Put a widget into a box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BOX </td><td>  c_ptr </td><td>  required </td><td>  The box into which to put the child

</td>
</tr>
<tr><td> CHILD </td><td>  c_ptr </td><td>  required </td><td>  The child to pack

</td>
</tr>
<tr><td> EXPAND </td><td>  boolean </td><td>  optional </td><td>  If TRUE then expand this child when
 		filling the box, if FALSE don't, (Default TRUE)

</td>
</tr>
<tr><td> FILL </td><td>  boolean </td><td>  optional </td><td>  If TRUE, then expand the widget when
 		expanding, if FALSE, then put space round it. (Default TRUE,
 		ignored if EXPAND==FALSE.

</td>
</tr>
<tr><td> PADDING </td><td>  c_int </td><td>  optional </td><td>  Extra space to put around the child in the
 		fill direction.

</td>
</tr>
<tr><td> ATEND </td><td>  boolean </td><td>  optional </td><td>  If present and TRUE, then put the child at
 		the end of the box rather than the start.
</td></tr></table>


#### hl_gtk_table_new


```fortran
  function hl_gtk_table_new(nrows, ncols, homogeneous, row_spacing, &
       & col_spacing, row_homogeneous, col_homogeneous) result(table)

    type(c_ptr) :: table
    integer(kind=c_int), intent(in), optional :: nrows, ncols
    integer(kind=c_int), intent(in), optional :: homogeneous
    integer(kind=c_int), intent(in), optional :: row_spacing, col_spacing
    integer(kind=c_int), intent(in), optional :: row_homogeneous,&
         & col_homogeneous

```
 Utility interface to create a table container


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> NROWS </td><td>  c_int </td><td>  optional </td><td>  The initial number of rows.

</td>
</tr>
<tr><td> NCOLS </td><td>  c_int </td><td>  optional </td><td>  The initial number of columns.

</td>
</tr>
<tr><td> HOMOGENEOUS </td><td>  boolean </td><td>  optional </td><td>  Whether the cells all have the
 	same size.

</td>
</tr>
<tr><td> ROW_HOMOGENEOUS </td><td>  boolean </td><td>  optional </td><td>  Whether the rows all have the
 	same size.

</td>
</tr>
<tr><td> COL_HOMOGENEOUS </td><td>  boolean </td><td>  optional </td><td>  Whether the columns all have the
 	same size.

</td>
</tr>
<tr><td> ROW_SPACING </td><td>  c_int </td><td>  optional </td><td>  Spacing between rows.

</td>
</tr>
<tr><td> COL_SPACING </td><td>  c_int </td><td>  optional </td><td>  Spacing between columns.
</td>
</tr></table>

 Note
 This is implemented as a GtkTable for Gtk+2.x and as a GtkGrid for 3.x
 For 2.x, the ROW and COL_HOMOGENEOUS settings are treated as HOMOGENOUS
 except that if both are given and their values differ then homogenous is
 not set.
 For 3.x the ROW and COL settings take precedence over the common setting.
 The NROWS and NCOLS arguments are ignored for Gtk+ 3.x

#### hl_gtk_table_attach


```fortran
  subroutine hl_gtk_table_attach(table, widget, ix, iy, xspan, yspan, &
       & xpad, ypad, xopts, yopts)

    type(c_ptr), intent(in) :: table, widget
    integer(kind=c_int), intent(in) :: ix, iy
    integer(kind=c_int), intent(in), optional :: xspan, yspan
    integer(kind=c_int), intent(in), optional :: xpad, ypad
    integer(kind=c_int), intent(in), optional :: xopts, yopts

```
 Attach a widget to a table


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TABLE </td><td>  c_ptr </td><td>  required </td><td>  The table to which to attach

</td>
</tr>
<tr><td> WIDGET </td><td>  c_ptr </td><td>  required </td><td>  The widget to attach to the table

</td>
</tr>
<tr><td> IX </td><td>  c_int </td><td>  required </td><td>  The cell number of the left edge of the widget

</td>
</tr>
<tr><td> IY </td><td>  c_int </td><td>  required </td><td>  The cell number of the top edge of the widget.

</td>
</tr>
<tr><td> XSPAN </td><td>  c_int </td><td>  optional </td><td>  How many cells to span in the X direction (1)

</td>
</tr>
<tr><td> YSPAN </td><td>  c_int </td><td>  optional </td><td>  How many cells to span in the Y direction (1)

</td>
</tr>
<tr><td> XPAD </td><td>  c_int </td><td>  optional </td><td>  Padding around the cell in the X direction

</td>
</tr>
<tr><td> YPAD </td><td>  c_int </td><td>  optional </td><td>  Padding in the Y direction

</td>
</tr>
<tr><td> XOPTS </td><td>  c_int </td><td>  optional </td><td>  X fill/expand options (from the
 		GtkAttachOptions enumerator, or 0 for none)

</td>
</tr>
<tr><td> YOPTS </td><td>  c_int </td><td>  optional </td><td>  Y fill/expand options.
</td>
</tr></table>

 N.B. GTK_SHRINK in the options is ignored in Gtk+ 3.x

#### hl_gtk_table_expand


```fortran
  subroutine hl_gtk_table_expand(table, ny, nx)

    type(c_ptr), intent(in) :: table
    integer(kind=c_int), intent(in), optional :: ny, nx

```
 Add rows and/or columns to a table


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TABLE </td><td>  c_ptr </td><td>  required </td><td>  The table to enlarge

</td>
</tr>
<tr><td> NY </td><td>  c_int </td><td>  optional </td><td>  How many rows to add

</td>
</tr>
<tr><td> NX </td><td>  c_int </td><td>  optional </td><td>  How many columns to add
</td>
</tr></table>

 To set an absolute size, use gtk_table_resize
 directly. Negative NX and/or NY will reduce the table.
 For Gtk+3.x this is a do-nothing routine.

#### hl_gtk_notebook_new


```fortran
  function hl_gtk_notebook_new(show_tabs, tab_position, popup, &
       & scrollable, group, switch_page, data) result(nbook)

    type(c_ptr) :: nbook
    integer(kind=c_int), intent(in), optional :: show_tabs
    integer(kind=c_int), intent(in), optional :: tab_position
    integer(kind=c_int), intent(in), optional :: popup, scrollable
    character(kind=c_char), intent(in), optional, dimension(*), target :: group
    type(c_funptr), optional :: switch_page
    type(c_ptr), intent(in), optional :: data

```
 Convenience function to create a notebook (tabbed) container


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SHOW_TABS </td><td>  boolean </td><td>  optional </td><td>  Whether the tabs are visible

</td>
</tr>
<tr><td> TAB_POSITION </td><td>  c_int </td><td>  optional </td><td>   Where the tabs are placed (from the
 		GtkPositionType enumerator).

</td>
</tr>
<tr><td> POPUP </td><td>  boolean </td><td>  optional </td><td>  Whether to have a popup tab selector.

</td>
</tr>
<tr><td> SCROLLABLE </td><td>  boolean </td><td>  optional </td><td>  Whether the tabs are scrollable if
 		there are too many to fit.

</td>
</tr>
<tr><td> GROUP </td><td>  string </td><td>  optional </td><td>  A group name for the notebook (needed if you
 		want to drag tabs from one book to another). N.B. For GTK+2,
 		this probably has to be a variable to work.

</td>
</tr>
<tr><td> SWITCH_PAGE </td><td>  c_funptr </td><td>  optional </td><td>  A callback to be called when the page
 		selection is changed (signal switch-page). Note that this
 		callback has 4 arguments; the notebook, the selected page, the
 		index of that page and the user data.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass the the switch-page callback.
</td></tr></table>


#### hl_gtk_notebook_add_page


```fortran
  function hl_gtk_notebook_add_page(nbook, page, position, at_start, &
       & reorderable, detachable, label) result(location)

    integer(kind=c_int) :: location
    type(c_ptr), intent(in) :: nbook, page
    integer(kind=c_int), intent(in), optional :: position
    integer(kind=c_int), intent(in), optional :: at_start, reorderable, &
         & detachable
    character(kind=c_char), dimension(*), intent(in), optional :: label

```
 Convenience function to add a page to a notebook.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> NBOOK </td><td>  c_ptr </td><td>  required </td><td>  The book to which to add the page

</td>
</tr>
<tr><td> PAGE </td><td>  c_ptr </td><td>  required </td><td>  The page to at to the book.

</td>
</tr>
<tr><td> POSITION </td><td>  c_int </td><td>  optional </td><td>  The position at which to add the page.

</td>
</tr>
<tr><td> AT_START </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to add at the start. (If neither
 		AT_START nor POSITION is given the page is added at the end).

</td>
</tr>
<tr><td> REORDERABLE </td><td>  boolean </td><td>  optional </td><td>  Whether the tab can be reordered by
 		drag and drop

</td>
</tr>
<tr><td> DETACHABLE </td><td>  boolean </td><td>  optional </td><td>  Whether the tab can be dragged to a
 		different notebook (requires a group name for the notebooks).

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  optional </td><td>  A label to show on the tab.
</td>
</tr></table>

 Returns the location at which the tab was added or -1 for failure.

#### hl_gtk_scrolled_window_new


```fortran
  function hl_gtk_scrolled_window_new(hpolicy, vpolicy, &
       & hsize, vsize, hadjustment, vadjustment) result(win)

    type(c_ptr) :: win
    integer(kind=c_int), intent(in), optional :: hpolicy, vpolicy
    integer(kind=c_int), intent(in), optional :: hsize, vsize
    type(c_ptr), intent(in), optional :: hadjustment, vadjustment

```
 Create a scrolled window, with convenient settings.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> HPOLICY </td><td>  c_int </td><td>  optional </td><td>  Whether to show the horizontal scrollbar
 		default- GTK_POLICY_AUTOMATIC, allowed- any GTK_POLICY_TYPE

</td>
</tr>
<tr><td> VPOLICY </td><td>  c_int </td><td>  optional </td><td>  Whether to show the vertical scrollbar
 		default- GTK_POLICY_AUTOMATIC, allowed- any GTK_POLICY_TYPE

</td>
</tr>
<tr><td> HSIZE </td><td>  c_int </td><td>  optional </td><td>  The size of the window in the horizontal
 		direction. 

</td>
</tr>
<tr><td> VSIZE </td><td>  c_int </td><td>  optional </td><td>  The size of the window in the vertical
 		direction.

</td>
</tr>
<tr><td> HADJUSTMENT </td><td>  c_ptr </td><td>  optional </td><td>  An adjustment widget to use in place
 		of the automatically generated scrollbar in the horizontal
 		direction.

</td>
</tr>
<tr><td> VADJUSTMENT </td><td>  c_ptr </td><td>  optional </td><td>  An adjustment widget to use in place
 		of the automatically generated scrollbar in the vertical
 		direction.
</td></tr></table>


#### hl_gtk_scrolled_window_add


```fortran
  subroutine hl_gtk_scrolled_window_add(win, child, viewport)
    type(c_ptr), intent(in) :: win, child
    integer(kind=c_int), intent(in), optional :: viewport

```
 Add a widget to a scrolled window.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIN </td><td>  c_ptr </td><td>  required </td><td>  The scrolled window.

</td>
</tr>
<tr><td> CHILD </td><td>  c_ptr </td><td>  required </td><td>  The widget to insert.

</td>
</tr>
<tr><td> VIEWPORT </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the child widget
 		requires a viewport between it and the scrolled window.
 		Unfortunately I can't see a way to determine automatically
 		whether this is needed.
</td></tr></table>



### Buttons

Convenience interfaces for regular buttons, checkboxes and radio menus.

#### hl_gtk_button_new


```fortran
  function hl_gtk_button_new(label, clicked, data, tooltip, sensitive, &
       & accel_key, accel_mods, accel_group, accel_flags, is_markup) result(but)

    type(c_ptr) :: but
    character(kind=c_char), dimension(*), intent(in) :: label
    type(c_funptr), optional :: clicked
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), optional, intent(in) :: accel_key
    integer(kind=c_int), optional, intent(in) :: accel_mods, accel_flags
    type(c_ptr), optional, intent(in) :: accel_group
    integer(kind=c_int), optional, intent(in) :: is_markup

```
 Higher-level button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label on the button

</td>
</tr>
<tr><td> CLICKED </td><td>  c_funptr </td><td>  optional </td><td>  callback routine for the "clicked" signal

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the clicked callback

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  tooltip to be displayed when the pointer
 		is held over the button.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.

</td>
</tr>
<tr><td> ACCEL_KEY </td><td>  string </td><td>  optional </td><td>  Set to the character value or code of a
 		key to use as an accelerator.

</td>
</tr>
<tr><td> ACCEL_MODS </td><td>  c_int </td><td>  optional </td><td>  Set to the modifiers for the accelerator.
 		(If not given then GTK_CONTROL_MASK is assumed).

</td>
</tr>
<tr><td> ACCEL_GROUP </td><td>  c_ptr </td><td>  optional </td><td>  The accelerator group to which the
 		accelerator is attached, must have been added to the top-level
 		window.

</td>
</tr>
<tr><td> ACCEL_FLAGS </td><td>  c_int </td><td>  optional </td><td>  Flags for the accelerator, if not present
 		then GTK_ACCEL_VISIBLE, is used (to hide the accelerator,
 		use ACCEL_FLAGS=0).

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_button_set_label


```fortran
  subroutine hl_gtk_button_set_label(button, label, is_markup)
    type(c_ptr), intent(in) :: button
    character(kind=c_char), dimension(*), intent(in) :: label
    integer(kind=c_int), intent(in), optional :: is_markup

```
 Set the label of a button, including using markup.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BUTTON </td><td>  c_ptr </td><td>  required </td><td>  The button to modify.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The new label for the button.

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		pango markup.
</td></tr></table>


#### hl_gtk_check_button_new


```fortran
  function hl_gtk_check_button_new(label, toggled, data, tooltip, &
       & initial_state, sensitive, is_markup, toggle) result(but)

    type(c_ptr) :: but
    character(kind=c_char), dimension(*), intent(in) :: label
    type(c_funptr), optional :: toggled
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional :: initial_state
    integer(kind=c_int), intent(in), optional :: sensitive, is_markup, toggle

```
 Higher level check box.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>   The label on the button.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the "toggled" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to/from the toggled callback.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the check_button.

</td>
</tr>
<tr><td> INITIAL_STATE </td><td>  integer </td><td>  optional </td><td>  set the initial state of the
               check_button.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.

</td>
</tr>
<tr><td> TOGGLE </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE to make a toggle button
 		rather than a check button.
</td></tr></table>


#### hl_gtk_radio_button_new


```fortran
  function hl_gtk_radio_button_new(group, label, toggled, data, tooltip, &
       & sensitive, is_markup) result(but)

    type(c_ptr) :: but
    type(c_ptr), intent(inout) :: group
    character(kind=c_char), dimension(*), intent(in) :: label
    type(c_funptr), optional :: toggled
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional :: sensitive, is_markup

```
 Radio button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group to which the button belongs.
 		This is an INOUT argument so it must be a variable
 		of type(c_ptr). To start a new group (menu) initialize
 		the variable to C_NULL_PTR, to add a new button use the value
 		returned from the last call to hl_gtk_radio_button_new. This
 		is the variable which you use to do things like setting the
 		selection.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label for the button.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  call back to be executed when the
 		button is toggled

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to/from the "toggled" callback.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the radio button

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_radio_group_set_select


```fortran
  subroutine hl_gtk_radio_group_set_select(group, index)

    type(c_ptr), intent(in) :: group
    integer(kind=c_int), intent(in) :: index

```
 Set the indexth button of a radio group


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu

</td>
</tr>
<tr><td> INDEX </td><td>  integer </td><td>  required </td><td>  The index of the button to set
 		(starting from the first as 0).
</td></tr></table>


#### hl_gtk_radio_group_get_select


```fortran
  function hl_gtk_radio_group_get_select(group) result(index)

    integer(kind=c_int) :: index
    type(c_ptr) :: group

```
 Find the selected button in a radio group.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu
</td></tr></table>


#### hl_gtk_button_set_label_markup


```fortran
  subroutine hl_gtk_button_set_label_markup(but, label)
    type(c_ptr) :: but
    character(kind=c_char), dimension(*), intent(in) :: label

```
 Set a markup label on a button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BUT </td><td>  c_ptr </td><td>  required </td><td>  The button to relabel

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The string (with Pango markup) to apply.
</td>
</tr></table>

 Normally if the label does not need Pango markup, then
 gtk_button_set_label can be used.


### Text Entry

Convenience functions for both single and multiple line text boxes.

The single line is just wrappers for the GtkEntry widget.

The multi line editor is based around the GtkTextView widget family.
The HL interface hides the text buffer from the user, except in some
callbacks where the signal is attached to the buffer not the view.

If you do need to access the text buffer directly it can be obtained with
the gtk_text_view_get_buffer function, or it can be returned via the
optional BUFFER argument to the constructor.

#### hl_gtk_entry_new


```fortran
  function hl_gtk_entry_new(len, editable, activate, data, tooltip, value, &
       & sensitive, changed, data_changed, delete_text, data_delete_text, &
       & insert_text, data_insert_text, focus_in_event, focus_out_event, &
       & data_focus_in, data_focus_out, size) result(entry)

    type(c_ptr) :: entry
    integer(kind=c_int), intent(in), optional :: len
    integer(c_int), intent(in), optional :: editable
    type(c_funptr), optional :: activate, focus_in_event, focus_out_event
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip, value
    integer(kind=c_int), intent(in), optional :: sensitive
    type(c_funptr), optional :: changed, delete_text, insert_text
    type(c_ptr), optional :: data_changed, data_delete_text, data_insert_text
    type(c_ptr), optional :: data_focus_in, data_focus_out
    integer(kind=c_int), intent(in), optional :: size

```
 Higher level text entry box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LEN </td><td>  integer </td><td>  optional </td><td>  The maximum length of the entry field.

</td>
</tr>
<tr><td> EDITABLE </td><td>  boolean </td><td>  optional </td><td>  whether the entry box can be edited
 		by the user

</td>
</tr>
<tr><td> ACTIVATE </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the "activate" signal

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the activate callback (this
 		is a plain DATA because the changed and other signals were
 		added later.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  tooltip to be displayed when the pointer
 		is held over the button.

</td>
</tr>
<tr><td> VALUE </td><td>  string </td><td>  optional </td><td>  An initial value for the entry box.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "changed" signal.

</td>
</tr>
<tr><td> DATA_CHANGED </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the changed callback.

</td>
</tr>
<tr><td> DELETE_TEXT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "delete-text" signal.

</td>
</tr>
<tr><td> DATA_DELETE_TEXT </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the delete_text
            callback

</td>
</tr>
<tr><td> INSERT_TEXT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "insert-text" signal.

</td>
</tr>
<tr><td> DATA_INSERT_TEXT </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the insert_text
            callback

</td>
</tr>
<tr><td> FOCUS_OUT_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-out-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_OUT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_out_event
 		callback

</td>
</tr>
<tr><td> FOCUS_IN_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-in-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_IN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_in_event
 		callback

</td>
</tr>
<tr><td> SIZE </td><td>  integer  </td><td>  optional  </td><td>  The X-size request for the widget. Y is set
 		to default (-1). Note that Gtk may make the widget bigger than
 		this if expand/fill options in the packing require it.
</td></tr></table>


#### hl_gtk_entry_get_text


```fortran
  subroutine hl_gtk_entry_get_text(entry, text, status)

    type(c_ptr), intent(in) :: entry
    character(len=*), intent(out) :: text
    integer(kind=c_int), optional, intent(out) :: status

```
 Return the text in an entry box as a fortran string.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ENTRY </td><td>  c_ptr </td><td>  required </td><td>  The text entry to read

</td>
</tr>
<tr><td> TEXT </td><td>  f_string </td><td>  required </td><td>  The text read.

</td>
</tr>
<tr><td> STATUS </td><td>  c_int </td><td>  optional </td><td>  Returns -1 if the string is truncated.
</td>
</tr></table>

 To return the text as a c-pointer use gtk_entry_get_text

#### hl_gtk_text_view_new


```fortran
  function hl_gtk_text_view_new(scroll, editable, changed, data_changed, &
       & insert_text, data_insert_text, delete_range, data_delete_range, &
       & initial_text, sensitive, tooltip, ssize, buffer, focus_in_event, &
       & focus_out_event, data_focus_in, data_focus_out) result(view)

    type(c_ptr) :: view
    type(c_ptr), intent(out), optional :: scroll
    integer(kind=c_int), intent(in), optional :: editable
    type(c_funptr), optional :: changed, insert_text, delete_range
    type(c_ptr), optional :: data_changed, data_insert_text, data_delete_range
    character(kind=c_char, len=*), dimension(:), intent(in), &
         & optional :: initial_text
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), optional :: tooltip
    integer(kind=c_int), dimension(:), optional :: ssize
    type(c_ptr), intent(out), optional :: buffer
    type(c_funptr), optional :: focus_in_event, focus_out_event
    type(c_ptr), optional :: data_focus_in, data_focus_out

```
 A multiline text edit widget


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  optional </td><td>  A scrolled window in which the text editor
 		is placed. If it is present, then it must be used used for
 		packing the widget into your application. If it is not used,
 		then scroll bars will not be added if the text goes beyond
 		the edge of the box.

</td>
</tr>
<tr><td> EDITABLE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make a non-editable text box.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "activate" signal.

</td>
</tr>
<tr><td> DATA_CHANGED </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to/from the activate
 		callback

</td>
</tr>
<tr><td> INSERT_TEXT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "insert-text" signal.
 		This handler is attached to the text buffer not the text view.

</td>
</tr>
<tr><td> DATA_INSERT_TEXT </td><td>  c_ptr </td><td>  optional </td><td>  User data for the insert-text callback.

</td>
</tr>
<tr><td> DELETE_RANGE </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "delete-range" signal.
 		This handler is attached to the text buffer not the text view.

</td>
</tr>
<tr><td> DATA_DELETE_RANGE </td><td>  c_ptr </td><td>  optional </td><td>  User data for the delete-range
 		callback.

</td>
</tr>
<tr><td> INITIAL_TEXT </td><td>  string() </td><td>  optional </td><td>  Initial text to put in the text window.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display when the pointer is
 		held over the widget.

</td>
</tr>
<tr><td> SSIZE </td><td>  c_int(2) </td><td>  optional </td><td>  Size of the scroll widget.

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  Variable to return the buffer pointer

</td>
</tr>
<tr><td> FOCUS_OUT_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-out-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_OUT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_out_event
 		callback

</td>
</tr>
<tr><td> FOCUS_IN_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-in-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_IN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_in_event
 		callback
</td>
</tr></table>

 NOTE -- The insert-text and delete-range callbacks take extra arguments. They
 are called before the buffer is actually modified. The changed callback is called
 after the change.

#### hl_gtk_text_view_insert


```fortran
  subroutine hl_gtk_text_view_insert(view, text, line, column, replace, &
       & at_cursor, buffer)

    type(c_ptr), intent(in) :: view
    character(len=*), dimension(:), intent(in) :: text
    integer(kind=c_int), optional, intent(in) :: line, column
    integer(kind=c_int), optional, intent(in) :: replace, at_cursor
    type(c_ptr), intent(in), optional :: buffer

```
 Insert text to an text view


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view into which to insert.

</td>
</tr>
<tr><td> TEXT </td><td>  string() </td><td>  required </td><td>  The text to insert.

</td>
</tr>
<tr><td> LINE </td><td>  c_int </td><td>  optional </td><td>  The line at which to insert (if omitted,
 		then the text is appended).

</td>
</tr>
<tr><td> COLUMN </td><td>  c_int </td><td>  optional </td><td>  The column as which to insert the text
 		(If omitted, then insert at the start of the line).

</td>
</tr>
<tr><td> REPLACE </td><td>  boolean </td><td>  optional </td><td>  If set to TRUE and LINE and COLUMN are omitted
 		then replace the text in the buffer.

</td>
</tr>
<tr><td> AT_CURSOR </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to insert the text at the
 		cursor.

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  The text buffer in which to insert the text
 		If this is given, then VIEW is ignored -- used in signal
 		handlers attached to the buffer.
</td></tr></table>


#### hl_gtk_text_view_delete


```fortran
  subroutine hl_gtk_text_view_delete(view, line, column, n_chars, n_lines, &
       & buffer)

    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(in), optional :: line, column, n_chars, n_lines
    type(c_ptr), intent(in), optional :: buffer

```
 Delete from a text view


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view from which to delete.

</td>
</tr>
<tr><td> LINE </td><td>  c_int </td><td>  optional </td><td>  The line at which to start the deletion

</td>
</tr>
<tr><td> COLUMN </td><td>  c_int </td><td>  optional </td><td>  The column at which to start the deletion.
 		required if N_CHARS is given. Ignored if N_LINES is given.

</td>
</tr>
<tr><td> N_CHARS </td><td>  c_int </td><td>  optional </td><td>  How many characters to delete.

</td>
</tr>
<tr><td> N_LINES </td><td>  c_int </td><td>  optional </td><td>  How many lines to delete.

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  The text buffer from which to delete. If this
 		is given, then VIEW is ignored, used in signal handlers
 		attached to the buffer.
</td>
</tr></table>

 If no location specifiers are given then the buffer is cleared

#### hl_gtk_text_view_get_text


```fortran
  subroutine hl_gtk_text_view_get_text(view, text, start_line, start_column, &
       & end_line, end_column, hidden, buffer)

    type(c_ptr), intent(in) :: view
    character(len=*), dimension(:), allocatable, intent(out) :: text
    integer(kind=c_int), intent(in), optional :: start_column, start_line, &
         & end_line, end_column
    integer(kind=c_int), intent(in), optional :: hidden
    type(c_ptr), intent(in), optional :: buffer

```
 Get text from s text view.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to read.

</td>
</tr>
<tr><td> TEXT </td><td>  string() </td><td>  required </td><td>  A variable to contain the output text.

</td>
</tr>
<tr><td> START_LINE </td><td>  c_int </td><td>  optional </td><td>  The first line to read.

</td>
</tr>
<tr><td> START_COLUMN </td><td>  c_int </td><td>  optional </td><td>  The column at which to start reading.

</td>
</tr>
<tr><td> END_LINE </td><td>  c_int </td><td>  optional </td><td>  The last line to read.

</td>
</tr>
<tr><td> END_COLUMN </td><td>  c_int </td><td>  optional </td><td>  The column at which to stop reading.

</td>
</tr>
<tr><td> HIDDEN </td><td>  boolean </td><td>  optional </td><td>  If set to FALSE, then do not get hidden
 		characters

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  The text buffer from which to read. If this
 		is given, then VIEW is ignored, useful for signal handlers
 		attached to the buffer.
</td>
</tr></table>

 Note the rules for selection.

 * If no selection arguments are present, the whole text is returned.
 * If either start_column or end_column is absent, but the matching line
 is present, then selection is by line.
 * If end_line is absent, but both columns are present, then the selection
 is within start_line
 * If neither start_line nor start_column is present, then the selection is
 from the start of the buffer
 * If neither end_line nor end_column is present, then the selection is
 to the end of the buffer.

#### hl_gtk_text_view_get_cursor


```fortran
  function hl_gtk_text_view_get_cursor(view, buffer) result(ipos)

    integer(kind=c_int), dimension(3) :: ipos
    type(c_ptr), intent(in) :: view
    type(c_ptr), intent(in), optional :: buffer

```
 Get the current cursor location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to query

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  The buffer to query (if given, then
 		VIEW is ignored).
</td>
</tr></table>

 Returns a 3-element array with the line, column and offset of the cursor

#### hl_gtk_text_view_get_selection


```fortran
  function hl_gtk_text_view_get_selection(view, s_start, s_end, buffer) &
       & result(issel)

    integer(kind=c_int) :: issel
    type(c_ptr), intent(in) :: view
    integer(kind=c_int), dimension(3), intent(out) :: s_start, s_end
    type(c_ptr), intent(in), optional :: buffer

```
 Get the selection range


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to query.

</td>
</tr>
<tr><td> S_START </td><td>  c_int() </td><td>  required </td><td>  The start of the selection. (line, column, offset)

</td>
</tr>
<tr><td> S_END </td><td>  c_int() </td><td>  required </td><td>  The end of the selection. (line, column, offset)

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  The text buffer to query. If present, then the
 		view argument is ignored.
</td>
</tr></table>

 Returns TRUE if there is a selection, FALSE if there isn't

#### hl_gtk_text_view_get_modified


```fortran
  function hl_gtk_text_view_get_modified(view) result(ismod)

    integer(kind=c_int) :: ismod
    type(c_ptr), intent(in) :: view

```
 Check if the buffer of a text view is modified


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to check.
</td>
</tr></table>

 N.B. No BUFFER argument is provided as gtk_text_buffer_get_modified
 is just a single call

#### hl_gtk_text_view_set_modified


```fortran
  subroutine hl_gtk_text_view_set_modified(view, state)

    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(in) :: state

```
 Set/clear the modified flag on the text buffer of a text view


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to set

</td>
</tr>
<tr><td> STATE </td><td>  boolean </td><td>  required </td><td>  The state to set the flag to.
</td></tr></table>


#### hl_gtk_text_view_get_info


```fortran
  subroutine hl_gtk_text_view_get_info(view, nlines, nchars, ncline, buffer)

    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(out), optional :: nlines, nchars
    integer(kind=c_int), intent(out), optional, allocatable, dimension(:) :: ncline
    type(c_ptr), intent(in), optional :: buffer

```
 Get various useful information about a text view


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The view to query

</td>
</tr>
<tr><td> NLINES </td><td>  c_int </td><td>  optional </td><td>  Return the number of lines in the view

</td>
</tr>
<tr><td> NCHARS </td><td>  c_int </td><td>  optional </td><td>  Return the number of characters in the view

</td>
</tr>
<tr><td> NCLINE </td><td>  c_int() </td><td>  optional </td><td>  Return the nuber of characters in each
 		line. Must be an allocatable array.

</td>
</tr>
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  If present use this buffer and ignore the
 		VIEW argument
</td></tr></table>




### Lists and Trees

These functions attempt to hide some of the complexity of the GtkTreeView
system of widgets and object, while still allowing the main functionality
to be accessed. Most possible renderers are supported (spinner is not).

There are three types of list and tree supported.

1. listn; A multi-column flat list.
2. list1; A single-column flat list, that allows only string values.
   (This is now implemented by calls to the corresponding listn routines).
   Editability is not available for list1.
3. tree; A tree view (similar to listn but with child rows).

#### hl_gtk_listn_new


```fortran
  function hl_gtk_listn_new(scroll, ncols, types, changed, data, multiple,&
       & width, titles, height, swidth, align, ixpad, iypad, renderers, &
       & sensitive, tooltip, sortable, editable, colnos, edited, &
       & data_edited, edited_text, data_edited_text, toggled,&
       & data_toggled, edited_spin, data_edited_spin, &
       & edited_combo, data_edited_combo, changed_combo, data_changed_combo,&
       & toggled_radio, data_toggled_radio,  &
       & hscroll_policy, vscroll_policy) result(list)

    type(c_ptr) :: list
    type(c_ptr), intent(out) :: scroll
    integer(kind=c_int), intent(in), optional :: ncols
    integer(kind=type_kind), dimension(:), intent(in), optional :: types
    type(c_funptr), optional :: changed
    type(c_ptr), intent(in), optional :: data
    integer(kind=c_int), intent(in), optional :: multiple
    integer(kind=c_int), intent(in), optional, dimension(:) :: width
    character(len=*), dimension(:), intent(in), optional :: titles, renderers
    integer(kind=c_int), intent(in), optional :: height, swidth
    real(kind=c_float), intent(in), optional, dimension(:) :: align
    integer(kind=c_int), intent(in), optional, dimension(:) :: ixpad, iypad
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional, dimension(:) :: sortable, editable
    type(c_funptr), optional :: edited, edited_text, toggled, edited_spin, &
         & edited_combo, changed_combo, toggled_radio
    type(c_ptr), optional, intent(in) :: data_edited, data_edited_text, &
         & data_toggled, data_edited_spin, data_edited_combo, &
         & data_changed_combo, data_toggled_radio
    integer(kind=c_int), dimension(:), allocatable, intent(out), optional, target :: colnos
    integer(kind=c_int), intent(in), optional :: hscroll_policy, vscroll_policy

```
 Make a multi column list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  required </td><td>  The scrollable widget to contain the list.
 		(This is used to pack the list)

</td>
</tr>
<tr><td> NCOLS </td><td>  c_int </td><td>  Optional </td><td>  The number of columns.

</td>
</tr>
<tr><td> TYPES </td><td>  GType() </td><td>  Optional </td><td>  The types for each column.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the "changed"
 		signal to the associated selection object.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to/from the callback.

</td>
</tr>
<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Whether multiple selections are allowed.

</td>
</tr>
<tr><td> WIDTH </td><td>  integer() </td><td>  optional </td><td>  The width of the displayed columns.

</td>
</tr>
<tr><td> TITLES </td><td>  string() </td><td>  optional </td><td>  Titles for the visible columns.

</td>
</tr>
<tr><td> HEIGHT </td><td>  c_int </td><td>  optional </td><td>  The height of the display (this is
            actually the height of the scroll box).

</td>
</tr>
<tr><td> SWIDTH </td><td>  c_int </td><td>  Optional </td><td>  The width for the scroll box

</td>
</tr>
<tr><td> ALIGN </td><td>  c_float() </td><td>  optional </td><td>  The alignment of the columns

</td>
</tr>
<tr><td> IXPAD </td><td>  c_int() </td><td>  optional </td><td>  The X-padding around the cells.

</td>
</tr>
<tr><td> IYPAD </td><td>  c_int() </td><td>  optional </td><td>  The Y-Padding around the cells.

</td>
</tr>
<tr><td> RENDERERS </td><td>  f_string() </td><td>  optional </td><td>  List of renderer types.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is intially sensitive.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  Tooltip for the widget

</td>
</tr>
<tr><td> SORTABLE </td><td>  boolean() </td><td>  optional </td><td>  Set whether the list can be sorted
 		on that column.

</td>
</tr>
<tr><td> EDITABLE </td><td>  boolean() </td><td>  optional </td><td>  Set whether the column can be edited.

</td>
</tr>
<tr><td> EDITED </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for the "edited"
 		signal on edited cells. N.B. Only a single callback can be set
 		if different actions are needed for different columns,
 		you must use the column number inside the callback. See
 		hl_gtk_listn_edit_cb for how to access the column numbers.
 		Used for all "text" dereived renderers unless overridden
 		by specific callbacks.

</td>
</tr>
<tr><td> DATA_EDITED </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited callback.

</td>
</tr>
<tr><td> EDITED_TEXT </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		text renderers (not applied to derived renderers).

</td>
</tr>
<tr><td> DATA_EDITED_TEXT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_text
 		 callback.

</td>
</tr>
<tr><td> EDITED_SPIN </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		spin button.

</td>
</tr>
<tr><td> DATA_EDITED_SPIN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_spin
 		 callback.

</td>
</tr>
<tr><td> EDITED_COMBO </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		the "edited" signal from a combo cell

</td>
</tr>
<tr><td> DATA_EDITED_COMBO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_combo
 		 callback.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for the "toggled"
 		signal from toggle renderers.

</td>
</tr>
<tr><td> DATA_TOGGLED </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the toggled callback.

</td>
</tr>
<tr><td> TOGGLED_RADIO </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for the
 		"toggled" signal from radio toggle renderers.

</td>
</tr>
<tr><td> DATA_TOGGLED_RADIO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the toggled callback
 		for radio toggle renderers

</td>
</tr>
<tr><td> CHANGED_COMBO </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "changed" signal from
 		a combo cell. This is not actually all that useful as the
 		edited signal will be emitted as soon as focus leaves the combo.

</td>
</tr>
<tr><td> DATA_CHANGED_COMBO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the changed callback.

</td>
</tr>
<tr><td> HSCROLL_POLICY </td><td>  int </td><td>  optional </td><td>  Horizontal scrolling policy for the
 		containing scroll window (default AUTOMATIC). 

</td>
</tr>
<tr><td> VSCROLL_POLICY </td><td>  int </td><td>  optional </td><td>  Vertical scrolling policy for the
 		containing scroll window (default AUTOMATIC). 
</td>
</tr></table>

 At least one of the array arguments or NCOLS must be given.
 If TYPES is not given, then strings are assumed.

 The following types of renderer are implemented.

 * "text" (hl_gtk_cell_text) A standard text box (can also have
 		numeric types.)
 * "toggle" (hl_gtk_cell_toggle) A toggle button (always
 		G_TYPE_BOOLEAN).
 * "radio" (hl_gtk_cell_radio) A toggle button with radio button
 		renderering. As far as I can see it is the programmer's
 		responsibility to deal with the exclusivity--there does not
 		appear to be an equivalent of the group for normal
 		radio buttons.
 * "combo" (hl_gtk_cell_combo) A combo box--the default model supports
 		strings only but user-defined models are possible.
 * "spin" (hl_gtk_cell_spin) A spin button. Always of type G_TYPE_DOUBLE.
 * "pixbuf" (hl_gtk_cell_pixbuf) A gdk_pixbuf. Always of type
 		gdk_pixbuf_get_type()
 * "progress" (hl_gtk_cell_progress) A progress bar. Always of type
 		G_TYPE_INT, not editable.
 * The spinner type is not (yet) implemented.

#### hl_gtk_listn_ins


```fortran
  subroutine hl_gtk_listn_ins(list, row)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in), optional :: row

```
 Insert a row into a tabular list.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list into which to insert the row.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  optional </td><td>  The row BEFORE which to insert the row
 		(append if absent)
</td></tr></table>


#### hl_gtk_listn_rem


```fortran
  subroutine hl_gtk_listn_rem(list, row)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), optional, intent(in) :: row

```
 Remove a row or clear a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to modify

</td>
</tr>
<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row to remove, if absent clear the list
</td></tr></table>


#### hl_gtk_listn_get_selections


```fortran
  function hl_gtk_listn_get_selections(list, indices, selection) result(count)

    integer(kind=c_int) :: count
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), dimension(:), allocatable, target, &
         & intent(out), optional :: indices
    type(c_ptr), optional :: selection

```
 Get the indices of the selected rows


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list whose selections are to be found.

</td>
</tr>
<tr><td> INDICES </td><td>  integer </td><td>  optional </td><td>  An allocatable array to return the
 		list of selections. (If count = 0 it will not be allocated).
 		If this argument is not given, then the number of
 		selected rows is returned.

</td>
</tr>
<tr><td> SELECTION </td><td>  c_ptr </td><td>  optional </td><td>  A selection. If this is given then LIST
           is ignored. This is most often used in the callback routine
           for the changed signal when that needs to find which element(s)
           are selected.
</td>
</tr></table>

 Returns the number of selections.

#### hl_gtk_listn_set_selection


```fortran
  subroutine  hl_gtk_listn_set_selection(list, row)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in), optional :: row

```
 Set the selected row in a list (single row only).


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  optional </td><td>  The row to select (absent or less than 0 is
 		 clear selection)
</td></tr></table>


#### hl_gtk_listn_set_cell


```fortran
  subroutine hl_gtk_listn_set_cell(list, row, col, &
       & svalue, fvalue, dvalue, ivalue, lvalue, l64value, logvalue, &
       & i8value, pbvalue)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row, col
    character(len=*), intent(in), optional :: svalue
    real(kind=c_float), intent(in), optional :: fvalue
    real(kind=c_double), intent(in), optional :: dvalue
    integer(kind=c_int), intent(in), optional :: ivalue
    integer(kind=c_long), intent(in), optional :: lvalue
    integer(kind=c_int64_t), intent(in), optional :: l64value
    logical, intent(in), optional :: logvalue
    integer(kind=c_int8_t), intent(in), optional :: i8value
    type(c_ptr), intent(in), optional :: pbvalue

```
 Set the value of a cell.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  required </td><td>  The row of the cell

</td>
</tr>
<tr><td> COL </td><td>  c_int </td><td>  required </td><td>  The column of the cell.

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  optional </td><td>  A string value for the cell.

</td>
</tr>
<tr><td> FVALUE </td><td>  float </td><td>  optional </td><td>  A single precision FP value for the cell.

</td>
</tr>
<tr><td> DVALUE </td><td>  double </td><td>  optional </td><td>  A double precision FP value for the cell.

</td>
</tr>
<tr><td> IVALUE </td><td>  c_int </td><td>  optional </td><td>  A normal integer value for the cell.

</td>
</tr>
<tr><td> LVALUE </td><td>  c_long </td><td>  optional </td><td>  A long integer value for the cell.

</td>
</tr>
<tr><td> L64VALUE </td><td>  c_int64_t </td><td>  optional </td><td>  A 64-bit integer value for the cell.

</td>
</tr>
<tr><td> LOGVALUE </td><td>  logical </td><td>  optional </td><td>  A logical value for the cell.

</td>
</tr>
<tr><td> I8VALUE </td><td>  int8_t </td><td>  optional </td><td>  An 8-bit integer value for the cell.

</td>
</tr>
<tr><td> PBVALUE </td><td>  c_ptr </td><td>  optional </td><td>  A pixbuf pointer value for the cell.
</td>
</tr></table>

 Note that reasonable conversions are made between types.

#### hl_gtk_listn_get_cell


```fortran
  subroutine hl_gtk_listn_get_cell(list, row, col, &
       & svalue, fvalue, dvalue, ivalue, lvalue, l64value, logvalue, &
       & i8value, pbvalue)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row, col
    character(len=*), intent(out), optional :: svalue
    real(kind=c_float), intent(out), optional :: fvalue
    real(kind=c_double), intent(out), optional :: dvalue
    integer(kind=c_int), intent(out), optional :: ivalue
    integer(kind=c_long), intent(out), optional :: lvalue
    integer(kind=c_int64_t), intent(out), optional :: l64value
    logical, intent(out), optional :: logvalue
    integer(kind=c_int8_t), intent(out), optional :: i8value
    type(c_ptr), intent(out), optional :: pbvalue

```
 Retrieve the value of a cell.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  required </td><td>  The row of the cell

</td>
</tr>
<tr><td> COL </td><td>  c_int </td><td>  required </td><td>  The column of the cell.

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  optional </td><td>  A string value from the cell.

</td>
</tr>
<tr><td> FVALUE </td><td>  float </td><td>  optional </td><td>  A single precision FP value from the cell.

</td>
</tr>
<tr><td> DVALUE </td><td>  double </td><td>  optional </td><td>  A double precision FP value from the cell.

</td>
</tr>
<tr><td> IVALUE </td><td>  c_int </td><td>  optional </td><td>  A normal integer value from the cell.

</td>
</tr>
<tr><td> LVALUE </td><td>  c_long </td><td>  optional </td><td>  A long integer value from the cell.

</td>
</tr>
<tr><td> L64VALUE </td><td>  c_int64_t </td><td>  optional </td><td>  A 64-bit integer value from the cell.

</td>
</tr>
<tr><td> LOGVALUE </td><td>  logical  </td><td>  optional </td><td>  A logical value from the cell.

</td>
</tr>
<tr><td> I8VALUE </td><td>  int8_t </td><td>  optional </td><td>  An 8-bit integer value from the cell.

</td>
</tr>
<tr><td> PBVALUE </td><td>  c_ptr </td><td>  optional </td><td>  A pixbuf pointer from the cell.
</td>
</tr></table>

 Note that a similar conversion system to the set_cell routine
 except that strings can only be returned to SVALUE.

#### hl_gtk_listn_move_row


```fortran
  subroutine hl_gtk_listn_move_row(list, row1, row2, after)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row1
    integer(kind=c_int), intent(in), optional :: row2
    integer(kind=c_int), intent(in), optional :: after

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW1 </td><td>  c_int </td><td>  required </td><td>  The index of the row to move.

</td>
</tr>
<tr><td> ROW2 </td><td>  c_int </td><td>  optional </td><td>  The location before which to place
 		the row. (If omitted, then move to start (or end if AFTER
 		is TRUE)).

</td>
</tr>
<tr><td> AFTER </td><td>  boolean </td><td>  optional </td><td>   Set this to TRUE to put the row after
 		the location instead of before.
</td></tr></table>


#### hl_gtk_listn_swap_rows


```fortran
  subroutine hl_gtk_listn_swap_rows(list, row1, row2)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row1, row2

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW1 </td><td>  c_int </td><td>  required </td><td>  The index of the first row to move.

</td>
</tr>
<tr><td> ROW2 </td><td>  c_int </td><td>  required </td><td>  The index of the second row to move
</td></tr></table>


#### hl_gtk_listn_reorder


```fortran
  subroutine hl_gtk_listn_reorder(list, indices)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in), dimension(:) :: indices

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> INDICES </td><td>  c_int() </td><td>  required </td><td>  The sorting array. The ith element
 		contains the old location of the new (i-1)th row.
</td></tr></table>


#### hl_gtk_listn_get_n_rows


```fortran
  function hl_gtk_listn_get_n_rows(list) result(nrows)

    integer(kind=c_int) :: nrows
    type(c_ptr), intent(in) :: list

```
 Return the number of rows in a list.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  the list to query
</td></tr></table>


#### hl_gtk_list1_new


```fortran
  function hl_gtk_list1_new(scroll, width, changed, data, multiple, &
       & sensitive, tooltip, title, height) result(list)

    type(c_ptr) :: list
    type(c_ptr), intent(out) :: scroll
    integer(kind=c_int), intent(in), optional :: width
    type(c_funptr), intent(in), optional :: changed
    type(c_ptr), intent(in), optional :: data
    integer(kind=c_int), intent(in),  optional :: multiple, sensitive
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    character(len=*), intent(in), optional :: title
    integer(kind=c_int), intent(in), optional :: height

```
 A single column selectable list based on the GTK Tree View


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  required </td><td>  The scroll box containing the list
 		(used for packing etc.)

</td>
</tr>
<tr><td> WIDTH </td><td>  integer </td><td>  optional </td><td>  The width of the displayed column.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the "changed"
           signal to the associated selection object.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to/from the callback.

</td>
</tr>
<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Whether multiple selections are allowed.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is intially sensitive.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  Tooltip for the widget

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the visible column.

</td>
</tr>
<tr><td> HEIGHT </td><td>  integer </td><td>  optional </td><td>  The height of the display (this is
            actually the height of the scroll box).
</td>
</tr></table>

 If other options (e.g. sortable columns or editable cells are needed,
 the use hl_gtk_listn_new with 1 column).

#### hl_gtk_list1_ins


```fortran
  subroutine hl_gtk_list1_ins(list, text, row)

    type(c_ptr), intent(in) :: list
    character(kind=c_char, len=*), intent(in), optional :: text
    integer(kind=c_int), intent(in), optional :: row

```
 Insert a row into a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to insert to.

</td>
</tr>
<tr><td> TEXT </td><td>  string </td><td>  optional </td><td>  The text to insert.

</td>
</tr>
<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row at which to insert the text
 		(omit to append)
</td></tr></table>


#### hl_gtk_list1_rem


```fortran
  subroutine hl_gtk_list1_rem(list, row)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), optional, intent(in) :: row

```
 Remove a row or clear a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to modify

</td>
</tr>
<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row to remove, if absent clear the list
</td></tr></table>


#### hl_gtk_list1_get_selections


```fortran
  function hl_gtk_list1_get_selections(list, indices, selection) result(count)

    integer(kind=c_int) :: count
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), dimension(:), allocatable, target, &
         & intent(out), optional :: indices
    type(c_ptr), optional :: selection

```
 Get the indices of the selected rows


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list whose selections are to be found.

</td>
</tr>
<tr><td> INDICES </td><td>  integer </td><td>  optional </td><td>  An allocatable array to return the
 		list of selections. (If count = 0 it will not be allocated).
 		If this argument is not given, then the number of
 		selected rows is returned.

</td>
</tr>
<tr><td> SELECTION </td><td>  c_ptr </td><td>  optional </td><td>  A selection. If this is given then LIST
           is ignored. This is most often used in the callback routine
           for the changed signal when that needs to find which element(s)
           are selected.
</td>
</tr></table>

 Returns the number of selections.

#### hl_gtk_list1_set_selection


```fortran
  subroutine  hl_gtk_list1_set_selection(list, row)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in), optional :: row

```
 Set the selected row in a list (single row only)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  optional </td><td>  The row to select (absent or .lt. 0
 		is clear selection)
</td></tr></table>


#### hl_gtk_list1_set_cell


```fortran
  subroutine hl_gtk_list1_set_cell(list, row, svalue)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row
    character(len=*), intent(in) :: svalue

```
 Set a cell in a single column list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  required </td><td>  The row of the cell

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  required </td><td>  A string value for the cell.
</td></tr></table>


#### hl_gtk_list1_get_cell


```fortran
  subroutine hl_gtk_list1_get_cell(list, row, svalue)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row
    character(len=*), intent(out) :: svalue

```
 Set a cell in a single column list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int </td><td>  required </td><td>  The row of the cell

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  required </td><td>  A string value from the cell.
</td></tr></table>


#### hl_gtk_list1_move_row


```fortran
  subroutine hl_gtk_list1_move_row(list, row1, row2, after)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row1
    integer(kind=c_int), intent(in), optional :: row2
    integer(kind=c_int), intent(in), optional :: after

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW1 </td><td>  c_int </td><td>  required </td><td>  The index of the row to move.

</td>
</tr>
<tr><td> ROW2 </td><td>  c_int </td><td>  optional </td><td>  The location before which to place
 		the row.

</td>
</tr>
<tr><td> AFTER </td><td>  boolean </td><td>  optional </td><td>   Set this to TRUE to put the row after
 		the location instead of before.
</td></tr></table>


#### hl_gtk_list1_swap_rows


```fortran
  subroutine hl_gtk_list1_swap_rows(list, row1, row2)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: row1, row2

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> ROW1 </td><td>  c_int </td><td>  required </td><td>  The index of the first row to move.

</td>
</tr>
<tr><td> ROW2 </td><td>  c_int </td><td>  required </td><td>  The index of the second row to move
</td></tr></table>


#### hl_gtk_list1_reorder


```fortran
  subroutine hl_gtk_list1_reorder(list, indices)
    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in), dimension(:), target :: indices

```
 Move a row in a list to a new location


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to work on.

</td>
</tr>
<tr><td> INDICES </td><td>  c_int() </td><td>  required </td><td>  The sorting array. The ith element
 		contains the old location of the new (i-1)th row.
</td></tr></table>


#### hl_gtk_list1_get_n_rows


```fortran
  function hl_gtk_list1_get_n_rows(list) result(nrows)

    integer(kind=c_int) :: nrows
    type(c_ptr), intent(in) :: list

```
 Return the number of rows in a list.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  the list to query
</td></tr></table>


#### hl_gtk_list1_set_cell_data_func


```fortran
  subroutine hl_gtk_list1_set_cell_data_func(list, func, &
       & data, destroy_notify)

    type(c_ptr), intent(in) :: list
    type(c_funptr), optional :: func
    type(c_ptr), optional :: data
    type(c_funptr), optional :: destroy_notify

```
 Add a custom rendering function to a column of a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to which to apply the rendering function

</td>
</tr>
<tr><td> FUNC </td><td>  c_funptr </td><td>  optional </td><td>  The function (actually subroutine)
 		to do the rendering (see GtkTreeCellDataFunc, for
 		details). Omit or set to C_NULL_FUNPTR to remove a function.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to the function.

</td>
</tr>
<tr><td> DESTROY_NOTIFY </td><td>  c_funptr </td><td>  optional </td><td>  A destroy notify subroutine.
</td></tr></table>


#### hl_gtk_tree_new


```fortran
  function hl_gtk_tree_new(scroll, ncols, types, changed, data, multiple,&
       & width, titles, height, swidth, align, ixpad, iypad, renderers, &
       & sensitive, tooltip, sortable, editable, colnos, edited, data_edited, &
       & edited_text, data_edited_text, toggled, data_toggled, &
       & edited_spin, data_edited_spin, &
       & edited_combo, data_edited_combo, changed_combo, data_changed_combo, &
       & toggled_radio, data_toggled_radio,  &
       & hscroll_policy, vscroll_policy) result(tree)

    type(c_ptr) :: tree
    type(c_ptr), intent(out) :: scroll
    integer(kind=c_int), intent(in), optional :: ncols
    integer(kind=type_kind), dimension(:), intent(in), optional :: types
    type(c_funptr), optional :: changed
    type(c_ptr), intent(in), optional :: data
    integer(kind=c_int), intent(in), optional :: multiple
    integer(kind=c_int), intent(in), optional, dimension(:) :: width
    character(len=*), dimension(:), intent(in), optional :: titles, renderers
    integer(kind=c_int), intent(in), optional :: height, swidth
    real(kind=c_float), intent(in), optional, dimension(:) :: align
    integer(kind=c_int), intent(in), optional, dimension(:) :: ixpad, iypad
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional, dimension(:) :: sortable, editable
    integer(kind=c_int), dimension(:), allocatable, intent(out), optional, target :: colnos
    type(c_funptr), optional :: edited, edited_text, toggled, edited_spin, &
         & edited_combo, changed_combo, toggled_radio
    type(c_ptr), optional, intent(in) :: data_edited, data_edited_text,&
         & data_toggled, data_edited_spin, data_edited_combo, &
         & data_changed_combo, data_toggled_radio
    integer(kind=c_int), intent(in), optional :: hscroll_policy, vscroll_policy

```
 Make a tree view


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  required </td><td>  The scrollable widget to contain the tree.
 		(This is used to pack the tree)

</td>
</tr>
<tr><td> NCOLS </td><td>  c_int </td><td>  Optional </td><td>  The number of columns.

</td>
</tr>
<tr><td> TYPES </td><td>  GType() </td><td>  Optional </td><td>  The types for each column.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the "changed"
 		signal to the associated selection object.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to/from the callback.

</td>
</tr>
<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Whether multiple selections are allowed.

</td>
</tr>
<tr><td> WIDTH </td><td>  integer() </td><td>  optional </td><td>  The width of the displayed columns.

</td>
</tr>
<tr><td> TITLES </td><td>  string() </td><td>  optional </td><td>  Titles for the visible columns.

</td>
</tr>
<tr><td> HEIGHT </td><td>  c_int </td><td>  optional </td><td>  The height of the display (this is
            actually the height of the scroll box).

</td>
</tr>
<tr><td> SWIDTH </td><td>  c_int </td><td>  Optional </td><td>  The width for the scroll box

</td>
</tr>
<tr><td> ALIGN </td><td>  c_float() </td><td>  optional </td><td>  The alignment of the columns

</td>
</tr>
<tr><td> IXPAD </td><td>  c_int() </td><td>  optional </td><td>  The X-padding around the cells.

</td>
</tr>
<tr><td> IYPAD </td><td>  c_int() </td><td>  optional </td><td>  The Y-Padding around the cells.

</td>
</tr>
<tr><td> </td><td>  </td><td>  </td><td> 

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is intially sensitive.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  Tooltip for the widget

</td>
</tr>
<tr><td> SORTABLE </td><td>  boolean() </td><td>  optional </td><td>  Set whether the tree can be sorted
 		on that column.

</td>
</tr>
<tr><td> EDITABLE </td><td>  boolean() </td><td>  optional </td><td>  Set whether the column can be edited.

</td>
</tr>
<tr><td> EDITED </td><td>  f_funptr </td><td>  optional </td><td>  An alternative callback for the "edited"
 		signal on edited cells. N.B. Only a single callback can be set
 		if different actions are needed for different columns,
 		you must use the column number inside the callback.

</td>
</tr>
<tr><td> DATA_EDITED </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited callback.

</td>
</tr>
<tr><td> EDITED_TEXT </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		text renderers (not applied to derived renderers).

</td>
</tr>
<tr><td> DATA_EDITED_TEXT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_text
 		 callback.

</td>
</tr>
<tr><td> EDITED_SPIN </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		spin button.

</td>
</tr>
<tr><td> DATA_EDITED_SPIN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_spin
 		 callback.

</td>
</tr>
<tr><td> EDITED_COMBO </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for
 		the "edited" signal from a combo cell

</td>
</tr>
<tr><td> DATA_EDITED_COMBO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the edited_combo
 		 callback.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for the "toggled"
 		signal from toggle renderers.

</td>
</tr>
<tr><td> DATA_TOGGLED </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the toggled callback.

</td>
</tr>
<tr><td> TOGGLED_RADIO </td><td>  c_funptr </td><td>  optional </td><td>  An alternative callback for the
 		"toggled" signal from radio toggle renderers.

</td>
</tr>
<tr><td> DATA_TOGGLED_RADIO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the toggled callback
 		for radio toggle renderers

</td>
</tr>
<tr><td> CHANGED_COMBO </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "changed" signal from
 		a combo cell. This is not actually all that useful as the
 		edited signal will be emitted as soon as focus leaves the combo.

</td>
</tr>
<tr><td> DATA_CHANGED_COMBO </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the changed callback.

</td>
</tr>
<tr><td> HSCROLL_POLICY </td><td>  int </td><td>  optional </td><td>  Horizontal scrolling policy for the
 		containing scroll window (default AUTOMATIC). 

</td>
</tr>
<tr><td> VSCROLL_POLICY </td><td>  int </td><td>  optional </td><td>  Vertical scrolling policy for the
 		containing scroll window (default AUTOMATIC). 
</td>
</tr></table>

 At least one of the array arguments or NCOLS must be given.
 If TYPES is not given, then strings are assumed.

 For renderer types see HL_GTK_LISTN_NEW.

#### hl_gtk_tree_ins


```fortran
  subroutine hl_gtk_tree_ins(tree, row, absrow)

    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), intent(in), optional, dimension(:) :: row
    integer(kind=c_int), intent(in), optional :: absrow

```
 Insert a row into a tabular tree.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree into which to insert the row.

</td>
</tr>
<tr><td> ROW </td><td>  c_int() </td><td>  optional </td><td>  The row BEFORE which to insert the row
 		(append if an element is -1) For example; to put a new row
 		after all other children of the second child of the fifth
 		top-level row use (/ 4, 1, -1 /).

</td>
</tr>
<tr><td> ABSROW </td><td>  c_int </td><td>  optional </td><td>  The row BEFORE which to insert the new row
 		treating the tree as a flat list.
</td></tr></table>


#### hl_gtk_tree_abs_iter


```fortran
  function hl_gtk_tree_abs_iter(tree, iter, index, model) result(valid)

    integer(kind=c_int) :: valid
    type(c_ptr), intent(in) :: tree
    type(gtktreeiter), intent(out), target :: iter
    integer(kind=c_int), intent(in) :: index
    type(c_ptr), intent(in), optional :: model

```
 Get the indexth iterator of a tree (treating it as a flat list)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree to traverse

</td>
</tr>
<tr><td> ITER </td><td>  gtktreeiter </td><td>  required </td><td>  The iterator found

</td>
</tr>
<tr><td> INDEX </td><td>  c_int </td><td>  required </td><td>   The location to be identified

</td>
</tr>
<tr><td> MODEL </td><td>  c_ptr </td><td>  optional </td><td>  The tree model (if this is given then TREE is
 		ignored)
</td>
</tr></table>

 Returns TRUE if the search was successful, FALSE otherwise (not usually
 called directly by applications).

#### hl_gtk_tree_row_iter


```fortran
  function hl_gtk_tree_row_iter(tree, iter, row, model) result(valid)

    type(gtktreeiter), target :: iter
    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), intent(in), dimension(:) :: row
    type(c_ptr), intent(in), optional :: model

```
 Get the iterator for a given row of the tree


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree to traverse

</td>
</tr>
<tr><td> ITER </td><td>  gtktreeiter </td><td>  required </td><td>  The iterator found

</td>
</tr>
<tr><td> ROW </td><td>  c_int() </td><td>  required </td><td>  The row specifier

</td>
</tr>
<tr><td> MODEL </td><td>  c_ptr </td><td>  optional </td><td>  The tree model (if this is given then TREE is
 		ignored)
</td></tr></table>


#### hl_gtk_tree_rem


```fortran
  subroutine hl_gtk_tree_rem(tree, row, absrow)

    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), optional, intent(in), dimension(:) :: row
    integer(kind=c_int), intent(in), optional :: absrow

```
 Remove a row or clear a tree


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree to modify

</td>
</tr>
<tr><td> ROW </td><td>  integer() </td><td>  optional </td><td>  The row to remove, if absent clear the tree

</td>
</tr>
<tr><td> ABSROW </td><td>  c_int </td><td>  optional </td><td>  The row to remove, treating the tree as a
 		flat list.
</td></tr></table>


#### hl_gtk_tree_get_selections


```fortran
  function hl_gtk_tree_get_selections(tree, indices, depths, &
       & selection) result(count)

    integer(kind=c_int) :: count
    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), dimension(:,:), allocatable, target, &
         & intent(out), optional :: indices
    integer(kind=c_int), dimension(:), allocatable, target, &
         & intent(out), optional :: depths
    type(c_ptr), intent(in), optional :: selection

```
 Get the indices of the selected rows


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree whose selections are to be found.

</td>
</tr>
<tr><td> INDICES </td><td>  c_int(,) </td><td>  optional </td><td>  An allocatable array to return the
 		tree of selections. (If count = 0 it will not be allocated).
 		If this argument is not given, then the number of
 		selected rows is returned.

</td>
</tr>
<tr><td> DEPTHS </td><td>  c_int() </td><td>  optional </td><td>  An allocatable array to return the depth
 		of each selection. (Strictly the last meaningful element
 		of each row of INDICES).

</td>
</tr>
<tr><td> SELECTION </td><td>  c_ptr </td><td>  optional </td><td>  A selection. If this is given then TREE
           is ignored. This is most often used in the callback routine
           for the changed signal when that needs to find which element(s)
           are selected.
</td>
</tr></table>

 Returns the number of selections.

#### hl_gtk_tree_set_cell


```fortran
  subroutine hl_gtk_tree_set_cell(tree, row, col, absrow, &
       & svalue, fvalue, dvalue, ivalue, lvalue, l64value, &
       & logvalue, i8value, pbvalue)

    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), intent(in), optional :: absrow, col
    integer(kind=c_int), intent(in), optional, dimension(:) :: row
    character(len=*), intent(in), optional :: svalue
    real(kind=c_float), intent(in), optional :: fvalue
    real(kind=c_double), intent(in), optional :: dvalue
    integer(kind=c_int), intent(in), optional :: ivalue
    integer(kind=c_long), intent(in), optional :: lvalue
    integer(kind=c_int64_t), intent(in), optional :: l64value
    logical, intent(in), optional :: logvalue
    integer(kind=c_int8_t), intent(in), optional :: i8value
    type(c_ptr), intent(in), optional :: pbvalue

```
 Set the value of a cell.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int() </td><td>  optional </td><td>  The row of the cell

</td>
</tr>
<tr><td> COL </td><td>  c_int </td><td>  optional </td><td>  The column of the cell, (Only optional to
 		allow format similar to the LISTs).

</td>
</tr>
<tr><td> ABSROW </td><td>  c_int </td><td>  optional </td><td>  The row, treating the tree as a flat list.

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  optional </td><td>  A string value for the cell.

</td>
</tr>
<tr><td> FVALUE </td><td>  float </td><td>  optional </td><td>  A single precision FP value for the cell.

</td>
</tr>
<tr><td> DVALUE </td><td>  double </td><td>  optional </td><td>  A double precision FP value for the cell.

</td>
</tr>
<tr><td> IVALUE </td><td>  c_int </td><td>  optional </td><td>  A normal integer value for the cell.

</td>
</tr>
<tr><td> LVALUE </td><td>  c_long </td><td>  optional </td><td>  A long integer value for the cell.

</td>
</tr>
<tr><td> L64VALUE </td><td>  c_int64_t </td><td>  optional </td><td>  A 64-bit integer value for the cell.

</td>
</tr>
<tr><td> LOGVALUE </td><td>  logical </td><td>  optional </td><td>  A logical value for the cell.

</td>
</tr>
<tr><td> I8VALUE </td><td>  int8_t </td><td>  optional </td><td>  An 8-bit integer value for the cell.

</td>
</tr>
<tr><td> PBVALUE </td><td>  c_ptr </td><td>  optional </td><td>  A pixbuf pointer value for the cell.
</td>
</tr></table>

 Note that reasonable conversions are made between types.

#### hl_gtk_tree_get_cell


```fortran
  subroutine hl_gtk_tree_get_cell(tree, row, col, absrow, &
       & svalue, fvalue, dvalue, ivalue, lvalue, l64value, logvalue, &
       & i8value, pbvalue)

    type(c_ptr), intent(in) :: tree
    integer(kind=c_int), intent(in), optional :: absrow, col
    integer(kind=c_int), intent(in), optional, dimension(:) :: row
    character(len=*), intent(out), optional :: svalue
    real(kind=c_float), intent(out), optional :: fvalue
    real(kind=c_double), intent(out), optional :: dvalue
    integer(kind=c_int), intent(out), optional :: ivalue
    integer(kind=c_long), intent(out), optional :: lvalue
    integer(kind=c_int64_t), intent(out), optional :: l64value
    logical, intent(out), optional :: logvalue
    integer(kind=c_int8_t), intent(out), optional :: i8value
    type(c_ptr), intent(out), optional :: pbvalue

```
 Retrieve the value of a cell.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TREE </td><td>  c_ptr </td><td>  required </td><td>  The tree containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  c_int() </td><td>  optional </td><td>  The row of the cell

</td>
</tr>
<tr><td> COL </td><td>  c_int </td><td>  optional </td><td>  The column of the cell. (Only optional to
 		allow format similar to the LISTs i.e. tree, row, column).

</td>
</tr>
<tr><td> ABSROW </td><td>  c_int </td><td>  optional </td><td>  The row of the cell, treating the tree as
 		a flat list.

</td>
</tr>
<tr><td> SVALUE </td><td>  string </td><td>  optional </td><td>  A string value from the cell.

</td>
</tr>
<tr><td> FVALUE </td><td>  float </td><td>  optional </td><td>  A single precision FP value from the cell.

</td>
</tr>
<tr><td> DVALUE </td><td>  double </td><td>  optional </td><td>  A double precision FP value from the cell.

</td>
</tr>
<tr><td> IVALUE </td><td>  c_int </td><td>  optional </td><td>  A normal integer value from the cell.

</td>
</tr>
<tr><td> LVALUE </td><td>  c_long </td><td>  optional </td><td>  A long integer value from the cell.

</td>
</tr>
<tr><td> L64VALUE </td><td>  c_int64_t </td><td>  optional </td><td>  A 64-bit integer value from the cell.

</td>
</tr>
<tr><td> LOGVALUE </td><td>  logical  </td><td>  optional </td><td>  A logical value from the cell.

</td>
</tr>
<tr><td> I8VALUE </td><td>  int8_t </td><td>  optional </td><td>  An 8-bit integer value from the cell.

</td>
</tr>
<tr><td> PBVALUE </td><td>  c_ptr </td><td>  optional </td><td>  A pixbuf pointer from the cell.
</td>
</tr></table>

 Note that a similar conversion system to the set_cell routine
 except that strings can only be returned to SVALUE.

#### hl_gtk_listn_combo_set_select


```fortran
  subroutine hl_gtk_listn_combo_set_select(view, row, colno, selection)
    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(in) :: row, colno, selection

```
 Set the selected item in a combo cell renderer.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The list view containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  int </td><td>  required </td><td>  The row number of the cell

</td>
</tr>
<tr><td> COLNO </td><td>  int </td><td>  required </td><td>  The column number with the cell

</td>
</tr>
<tr><td> SELECTION </td><td>  int </td><td>  required </td><td>  The element of the combo to set.
</td></tr></table>


#### hl_gtk_tree_combo_set_select


```fortran
  subroutine hl_gtk_tree_combo_set_select(view, row, colno, absrow, selection)
    type(c_ptr), intent(in) :: view
    integer(kind=c_int), dimension(:), intent(in), optional :: row
    integer(kind=c_int), intent(in), optional ::  colno, absrow, selection

```
 Set the selected item in a combo cell renderer.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The list view containing the cell.

</td>
</tr>
<tr><td> ROW </td><td>  int() </td><td>  optional </td><td>  The row number of the cell

</td>
</tr>
<tr><td> COLNO </td><td>  int </td><td>  optional </td><td>  The column number with the cell (Only optional to
 		allow format similar to the LISTs).

</td>
</tr>
<tr><td> ABSROW </td><td>  c_int </td><td>  optional </td><td>  The row, treating the tree as a flat list.

</td>
</tr>
<tr><td> SELECTION </td><td>  int </td><td>  required </td><td>  The element of the combo to set.
</td></tr></table>


#### hl_gtk_listn_edit_cb


```fortran
  subroutine hl_gtk_listn_edit_cb(renderer, path, text, gdata) bind(c)
    type(c_ptr), value :: renderer, path, text, gdata
```
 Default callback for list cell edited.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> TEXT </td><td>  c_ptr </td><td>  required </td><td>  The text to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, Not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.
 This routine is not normally called by the application developer.

#### hl_gtk_listn_toggle_cb


```fortran
  subroutine hl_gtk_listn_toggle_cb(renderer, path, gdata) bind(c)
    type(c_ptr), value :: renderer, path, gdata

```
 Default call back for a toggle button in a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, Not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.
 This routine is not normally called by the application developer.

#### hl_gtk_listn_rtoggle_cb


```fortran
  subroutine hl_gtk_listn_rtoggle_cb(renderer, path, gdata) bind(c)
    type(c_ptr), value :: renderer, path, gdata

```
 Default callback for a toggle button in a list


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, Not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.
 This routine is not normally called by the application developer.

#### hl_gtk_tree_edit_cb


```fortran
  subroutine hl_gtk_tree_edit_cb(renderer, path, text, gdata) bind(c)
    type(c_ptr), value :: renderer, path, text, gdata

```
 Default callback for tree cell edited.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> TEXT </td><td>  c_ptr </td><td>  required </td><td>  The text to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.

 This routine is not normally called by the application developer.

#### hl_gtk_tree_toggle_cb


```fortran
  subroutine hl_gtk_tree_toggle_cb(renderer, path, gdata) bind(c)
    type(c_ptr), value :: renderer, path, gdata

```
 Default call back for a toggle button in a tree


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, Not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.
 This routine is not normally called by the application developer.

#### hl_gtk_tree_rtoggle_cb


```fortran
  subroutine hl_gtk_tree_rtoggle_cb(renderer, path, gdata) bind(c)
    type(c_ptr), value :: renderer, path, gdata

```
 Default call back for a toggle button in a tree with the radio
 option set.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer which sent the signal

</td>
</tr>
<tr><td> PATH </td><td>  c_ptr </td><td>  required </td><td>  The path at which to insert

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data, Not used.
</td>
</tr></table>

 The column number is passed via the "column-number" gobject data value.
 The treeview containing the cell is passed via the "view" gobject
 data value.
 The row number is passed as a string in the PATH argument.
 This routine is not normally called by the application developer.
 The routine clears the settings on all buttons at the same level as
 the button that was pressed.

#### hl_gtk_list_tree_set_cell_data_func


```fortran
  subroutine hl_gtk_list_tree_set_cell_data_func(list, colno, func, &
       & data, destroy_notify)

    type(c_ptr), intent(in) :: list
    integer(kind=c_int), intent(in) :: colno
    type(c_funptr), optional :: func
    type(c_ptr), optional :: data
    type(c_funptr), optional :: destroy_notify

```
 Add a custom rendering function to a column of a list or tree


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to which to apply the rendering function

</td>
</tr>
<tr><td> COLNO </td><td>  c_int </td><td>  required </td><td>  The column index to which to apply it.

</td>
</tr>
<tr><td> FUNC </td><td>  c_funptr </td><td>  optional </td><td>  The function (actually subroutine)
 		to do the rendering (see GtkTreeCellDataFunc, for
 		details). Omit or set to C_NULL_FUNPTR to remove a function.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to the function.

</td>
</tr>
<tr><td> DESTROY_NOTIFY </td><td>  c_funptr </td><td>  optional </td><td>  A destroy notify subroutine.
</td>
</tr></table>

 This routine is always accessed by one of the interfaces,
 hl_gtk_tree_set_cell_data_func or hl_gtk_listn_set_cell_data_func.

#### hl_gtk_list_tree_add_column


```fortran
  subroutine hl_gtk_list_tree_add_column(icol, view, is_list, type, &
       & editable, ixpad, iypad, align, titles, sortable, width,&
       & renderers, edited, data_edited, edited_text, data_edited_text, &
       & toggled, data_toggled, edited_spin, data_edited_spin, edited_combo, &
       & data_edited_combo, changed_combo, data_changed_combo, toggled_radio, &
       & data_toggled_radio)
    integer(kind=c_int), intent(in) :: icol
    type(c_ptr), intent(in), target :: view
    logical, intent(in) :: is_list
    integer(kind=type_kind), intent(in) :: type
    integer(kind=c_int), dimension(:), optional, intent(in) :: editable, &
         & ixpad, iypad, sortable, width
    real(kind=c_float), intent(in), optional, dimension(:) :: align
    character(len=*), dimension(:), intent(in), optional :: titles, renderers
    type(c_funptr), optional :: edited, edited_text, toggled, edited_spin, &
         & edited_combo, changed_combo, toggled_radio
    type(c_ptr), optional, intent(in) :: data_edited, data_edited_text, &
         & data_toggled, data_edited_spin, data_edited_combo, &
         & data_changed_combo, data_toggled_radio

```
 Add a column to a list or tree view. (private)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ICOL </td><td>  int </td><td>  required </td><td>  The column number

</td>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The list or tree view to modify

</td>
</tr>
<tr><td> IS_LIST </td><td>  logical </td><td>  required </td><td>  .true. for a list, .false. for a tree.
</td>
</tr></table>

 The optional arguments are identical to the corresponding arguments in
 hl_gtk_listn_new and hl_gtk_tree_new.

 This routine is not called by the application developer, but exists to
 reduce code duplication.

#### hl_gtk_list_tree_set_gvalue


```fortran
  subroutine hl_gtk_list_tree_set_gvalue(val, ctype, svalue, fvalue, dvalue, &
       & ivalue, lvalue, l64value, logvalue, i8value, pbvalue)
    type(c_ptr), intent(inout) :: val
    integer(kind=type_kind) :: ctype
    character(len=*), intent(in), optional :: svalue
    real(kind=c_float), intent(in), optional :: fvalue
    real(kind=c_double), intent(in), optional :: dvalue
    integer(kind=c_int), intent(in), optional :: ivalue
    integer(kind=c_long), intent(in), optional :: lvalue
    integer(kind=c_int64_t), intent(in), optional :: l64value
    logical, intent(in), optional :: logvalue
    integer(kind=c_int8_t), intent(in), optional :: i8value
    type(c_ptr), intent(in), optional :: pbvalue

```
 Set a gvalue to the appropriate type and value to set a list or
 tree cell. (private)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VAL </td><td>  c_ptr </td><td>  required </td><td>  The C address of the gvalue.

</td>
</tr>
<tr><td> CTYPE </td><td>  int(kind_type)  </td><td>  required </td><td>  The type of the cell.
</td>
</tr></table>

 The optional arguments are the same as for the set_cell routines.

#### hl_gtk_list_tree_get_gvalue


```fortran
  subroutine hl_gtk_list_tree_get_gvalue(val, ctype, &
       & svalue, fvalue, dvalue, ivalue, lvalue, l64value, logvalue, &
       & i8value, pbvalue)
    type(c_ptr), intent(in) :: val
    integer(kind=type_kind), intent(in) :: ctype
    character(len=*), intent(out), optional :: svalue
    real(kind=c_float), intent(out), optional :: fvalue
    real(kind=c_double), intent(out), optional :: dvalue
    integer(kind=c_int), intent(out), optional :: ivalue
    integer(kind=c_long), intent(out), optional :: lvalue
    integer(kind=c_int64_t), intent(out), optional :: l64value
    logical, intent(out), optional :: logvalue
    integer(kind=c_int8_t), intent(out), optional :: i8value
    type(c_ptr), intent(out), optional :: pbvalue

```
 Get the contents of a Gvalue (private)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VAL </td><td>  c_ptr </td><td>  required </td><td>  The GValue

</td>
</tr>
<tr><td> CTYPE </td><td>  int(type_kind) </td><td>  required </td><td>  The type of value it contains.
</td>
</tr></table>

 The output arguments are identical to the get_cell routines.

#### hl_gtk_list_tree_type_adjust


```fortran
  subroutine hl_gtk_list_tree_type_adjust(types, renderers)
    integer(kind=type_kind), dimension(:), intent(inout) :: types
    character(len=*), dimension(:), intent(in) :: renderers

```
 Ensure that the types are appropriate to the renderers.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TYPES </td><td>  type_kind </td><td>  required </td><td>  The list of types (updated as needed)

</td>
</tr>
<tr><td> RENDERERS </td><td>  f_string() </td><td>  required </td><td>  The list of renderers.
</td></tr></table>


#### hl_gtk_list_tree_config_spin


```fortran
  subroutine hl_gtk_list_tree_config_spin(view, colno, vmin, vmax, &
       & step, bigstep, value, digits, rate)
    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(in) :: colno
    real(kind=c_double), intent(in), optional :: vmin, vmax, step, &
         & bigstep, value
    integer(kind=c_int), intent(in), optional :: digits
    real(kind=c_double), intent(in), optional :: rate

```
 Set up a spin button in a list or tree.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The treeview containing the spin button.

</td>
</tr>
<tr><td> COLNO </td><td>  int </td><td>  required </td><td>  The column with the spin button.

</td>
</tr>
<tr><td> MIN </td><td>  double </td><td>  optional </td><td>  The minimum value for the spin button

</td>
</tr>
<tr><td> MAX </td><td>  double </td><td>  optional </td><td>  The maximum value for the spin button.

</td>
</tr>
<tr><td> STEP </td><td>  double </td><td>  optional </td><td>  The step size for the spin button.

</td>
</tr>
<tr><td> BIGSTEP </td><td>  double </td><td>  optional </td><td>  The "jump" size for the spin button (not
 		actually very useful).

</td>
</tr>
<tr><td> VALUE </td><td>  double </td><td>  optional </td><td>  The value for the spin button.

</td>
</tr>
<tr><td> DIGITS </td><td>  int </td><td>  optional </td><td>  How many digits to show.

</td>
</tr>
<tr><td> RATE </td><td>  double </td><td>  optional </td><td>  The climb rate.
</td>
</tr></table>

 This routine is always called through the interfaces,
 hl_gtk_listn_config_spin or  hl_gtk_tree_config_spin

#### hl_gtk_list_tree_combo_model_attach


```fortran
  subroutine hl_gtk_list_tree_combo_model_attach(renderer, cmodel, colno)
    type(c_ptr), intent(in) :: renderer
    type(c_ptr), intent(in), optional :: cmodel
    integer(kind=c_int), optional, intent(in) :: colno

```
 Create a tree model suitable for a GtkCellRendererCombo and attach
 it to the renderer.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> RENDERER </td><td>  c_ptr </td><td>  required </td><td>  The renderer to which the model
 		will be attached.

</td>
</tr>
<tr><td> CMODEL </td><td>  c_ptr </td><td>  optional </td><td>  A custom model for the combobox

</td>
</tr>
<tr><td> COLNO </td><td>  int </td><td>  optional </td><td>  Which column of the custom model contains
 		the text.
 
 This routine is automatically called by the list/tree constructor if needed.
 To explicitly set a different model, use one of its aliases
 hl_gtk_listn_combo_set_model or hl_gtk_tree_combo_set_model.
 The default model is a 1-column list with the strings (indices can
 be obtained from the PATH argument in the edited hander.
</td></tr></table>


#### hl_gtk_list_tree_combo_model_config


```fortran
  subroutine  hl_gtk_list_tree_combo_model_config(view, colno, vals, &
       & append, has_entry)
    type(c_ptr), intent(in) :: view
    integer(kind=c_int), intent(in) :: colno
    character(len=*), intent(in), dimension(:), optional :: vals
    integer(kind=c_int), intent(in), optional :: append, has_entry

```
 Set the strings in the combo model.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The tree view that contains the combo
 		cell renderer.

</td>
</tr>
<tr><td> COLNO </td><td>  c_int </td><td>  required </td><td>  The column number of the combo renderer.

</td>
</tr>
<tr><td> VALS </td><td>  f_string() </td><td>  required </td><td>  The strings for the combo box.

</td>
</tr>
<tr><td> APPEND </td><td>  c_int </td><td>  optional </td><td>  Set to TRUE to add the strings to those
 		already present, otherwise the strings are replaced.

</td>
</tr>
<tr><td> HAS_ENTRY </td><td>  c_int </td><td>  optional </td><td>  Set to TRUE to add an entry field to
 		the combo. Set to FALSE to remove an entry field.
</td>
</tr></table>

 This routine is always accessed by its aliases hl_gtk_tree_config_combo
 or hl_gtk_listn_config_combo



### Pulldown Menu

Implements the GtkMenuBar menu system.

#### hl_gtk_menu_new


```fortran
  function hl_gtk_menu_new(orientation, bar) result(menu)

    type(c_ptr) :: menu
    integer(kind=c_int), intent(in), optional :: orientation, bar

```
 Menu initializer (mainly for consistency)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ORIENTATION </td><td>  integer </td><td>  optional </td><td>  Whether to lay out the top level
 		horizontally or vertically.

</td>
</tr>
<tr><td> BAR </td><td>  boolean </td><td>  optional </td><td>  Set this to FALSE to create a GtkMenu rather than
 		a GtkMenuBar (useful in creating context menus).
</td></tr></table>


#### hl_gtk_menu_submenu_new


```fortran
  function hl_gtk_menu_submenu_new(menu, label, tooltip, pos, is_markup) &
       & result(submenu)

    type(c_ptr) :: submenu
    type(c_ptr) :: menu
    character(kind=c_char), dimension(*), intent(in) :: label
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional :: pos
    integer(kind=c_int), intent(in), optional :: is_markup

```
 Make a submenu node


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MENU </td><td>  c_ptr </td><td>  required </td><td>   The parent of the submenu

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label of the submenu

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the submenu.

</td>
</tr>
<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_menu_item_new


```fortran
  function hl_gtk_menu_item_new(menu, label, activate, data, tooltip, &
       & pos, tearoff, sensitive, accel_key, accel_mods, accel_group, &
       & accel_flags, is_markup) result(item)

    type(c_ptr) ::  item
    type(c_ptr) :: menu
    character(kind=c_char), dimension(*), intent(in), optional :: label
    type(c_funptr), optional :: activate
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), intent(in), optional :: pos
    integer(kind=c_int), intent(in), optional :: tearoff, sensitive
    character(kind=c_char), dimension(*), optional, intent(in) :: accel_key
    integer(kind=c_int), optional, intent(in) :: accel_mods, accel_flags
    type(c_ptr), optional, intent(in) :: accel_group
    integer(kind=c_int), intent(in), optional :: is_markup

```
 Make a menu item or separator


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MENU </td><td>  c_ptr </td><td>  required </td><td>  The parent menu.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  optional </td><td>  The label for the menu, if absent then insert
 		a separator.

</td>
</tr>
<tr><td> ACTIVATE </td><td>  c_funptr </td><td>  optional </td><td>  The callback function for the
 		activate signal

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the callback.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the menu item.

</td>
</tr>
<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)

</td>
</tr>
<tr><td> TEAROFF </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to make a tearoff point.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> ACCEL_KEY </td><td>  string </td><td>  optional </td><td>  Set to the character value or code of a
 		key to use as an accelerator.

</td>
</tr>
<tr><td> ACCEL_MODS </td><td>  c_int </td><td>  optional </td><td>  Set to the modifiers for the accelerator.
 		(If not given then GTK_CONTROL_MASK is assumed).

</td>
</tr>
<tr><td> ACCEL_GROUP </td><td>  c_ptr </td><td>  optional </td><td>  The accelerator group to which the
 		accelerator is attached, must have been added to the top-level
 		window.

</td>
</tr>
<tr><td> ACCEL_FLAGS </td><td>  c_int </td><td>  optional </td><td>  Flags for the accelerator, if not present
 		then GTK_ACCEL_VISIBLE, is used (to hide the accelerator,
 		use ACCEL_FLAGS=0).

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_check_menu_item_new


```fortran
  function hl_gtk_check_menu_item_new(menu, label, toggled, data, &
       & tooltip, pos, initial_state, sensitive, is_markup)  result(item)

    type(c_ptr) ::  item
    type(c_ptr) :: menu
    character(kind=c_char), dimension(*), intent(in) :: label
    type(c_funptr), optional :: toggled
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), optional, intent(in) :: pos
    integer(kind=c_int), optional, intent(in) :: initial_state
    integer(kind=c_int), optional, intent(in) :: sensitive, is_markup

```
 Make a check button menu item.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MENU </td><td>  c_ptr </td><td>  required </td><td>  The parent menu.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label for the menu.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  The callback function for the
 		"toggled" signal

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the callback.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the menu item.

</td>
</tr>
<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)

</td>
</tr>
<tr><td> INITIAL_STATE </td><td>  boolean </td><td>  optional </td><td>  Whether the item is initially selected.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_radio_menu_item_new


```fortran
  function hl_gtk_radio_menu_item_new(group, menu, label, toggled, data, &
       & tooltip, pos, sensitive, is_markup)  result(item)

    type(c_ptr) :: item
    type(c_ptr), intent(inout) ::  group
    type(c_ptr), intent(in) :: menu
    character(kind=c_char), dimension(*), intent(in) :: label
    type(c_funptr), optional :: toggled
    type(c_ptr), optional :: data
    character(kind=c_char), dimension(*), intent(in), optional :: tooltip
    integer(kind=c_int), optional, intent(in) :: pos
    integer(kind=c_int), optional, intent(in) :: sensitive, is_markup

```
 Make a radio button menu item


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group for the radio item (C_NULL_PTR for a
 		new group).

</td>
</tr>
<tr><td> MENU </td><td>  c_ptr </td><td>  required </td><td>  The parent menu.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label for the menu.

</td>
</tr>
<tr><td> TOGGLED </td><td>  c_funptr </td><td>  optional </td><td>  The callback function for the
 		"toggled" signal

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the callback.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the menu item.

</td>
</tr>
<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> IS_MARKUP </td><td>  boolean </td><td>  optional </td><td>  Set this to TRUE if the label contains
 		Pango markup.
</td></tr></table>


#### hl_gtk_radio_menu_group_set_select


```fortran
  subroutine hl_gtk_radio_menu_group_set_select(group, index)
    type(c_ptr), intent(in) :: group
    integer(kind=c_int), intent(in) :: index

```
 Set the indexth button of a radio menu group


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu

</td>
</tr>
<tr><td> INDEX </td><td>  integer </td><td>  required </td><td>  The index of the button to set
 		(starting from the first as 0).
</td></tr></table>


#### hl_gtk_menu_item_set_label_markup


```fortran
  subroutine hl_gtk_menu_item_set_label_markup(item, label)
    type(c_ptr) :: item
    character(kind=c_char), dimension(*), intent(in) :: label

```
 Set a markup label on a menu item


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ITEM </td><td>  c_ptr </td><td>  required </td><td>  The menu item to relabel

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The string (with Pango markup) to apply.
</td>
</tr></table>

 Normally if the label does not need Pango markup, then
 gtk_menu_item_set_label can be used.


### Progress Bar

Implements the GtkProgressBar widget. Includes the facility to
make a bar display "n of m" as well as the usual fraction.

#### hl_gtk_progress_bar_new


```fortran
  function hl_gtk_progress_bar_new(vertical, reversed, step) result(bar)

    type(c_ptr) :: bar
    integer(kind=c_int), optional :: vertical, reversed
    real(kind=c_double), optional :: step

```
 Intializer for a progress bar


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VERTICAL </td><td>  boolean </td><td>  optional </td><td>  The orientation of the bar.

</td>
</tr>
<tr><td> REVERSED </td><td>  boolean </td><td>  optional </td><td>  Whether the direction of the bar should
 		be reversed.

</td>
</tr>
<tr><td> STEP </td><td>  double </td><td>  optional </td><td>  The fractional step to advance when
 		pulsing the bar
</td></tr></table>


#### hl_gtk_progress_bar_set_f


```fortran
  subroutine hl_gtk_progress_bar_set_f(bar, val, string, text)

    type(c_ptr) :: bar
    real(kind=c_double), optional :: val
    integer(kind=c_int), optional :: string
    character(len=*), intent(in), optional:: text

```
 Set the value of a progress bar (fraction or pulse)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BAR </td><td>  c_ptr </td><td>  required </td><td>  The bar to set

</td>
</tr>
<tr><td> VAL </td><td>  double </td><td>  optional </td><td>  The value to set. If absent, the bar is pulsed

</td>
</tr>
<tr><td> STRING </td><td>  boolean </td><td>  optional </td><td>  Whether to put a string on the bar.

</td>
</tr>
<tr><td> TEXT </td><td>  string </td><td>  optional </td><td>  Text to put in the bar, (overrides STRING)
</td>
</tr></table>

 This routine is normally accessed via the generic interface
 hl_gtk_progress_bar_set

#### hl_gtk_progress_bar_set_ii


```fortran
  subroutine hl_gtk_progress_bar_set_ii(bar, val, maxv, string, text)

    type(c_ptr) :: bar
    integer(kind=c_int) :: val, maxv
    integer(kind=c_int), optional :: string
    character(len=*), intent(in), optional:: text

```
 Set the value of a progress bar (n of m)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BAR </td><td>  c_ptr </td><td>  required </td><td>  The bar to set

</td>
</tr>
<tr><td> VAL </td><td>  int </td><td>  required </td><td>  The value to set.

</td>
</tr>
<tr><td> MAXV </td><td>  int </td><td>  required </td><td>  The maximum value for the bar

</td>
</tr>
<tr><td> STRING </td><td>  boolean </td><td>  optional </td><td>  Whether to put a string on the bar.

</td>
</tr>
<tr><td> TEXT </td><td>  string </td><td>  optional </td><td>  Text to put in the bar, (overrides STRING)
</td>
</tr></table>

 This routine is normally accessed via the generic interface
 hl_gtk_progress_bar_set


### Sliders and Spin buttons

```fortran
use gtk_hl_spin_slider
```
GTK sliders and spin buttons use floating point values, the HL interface
implements an automatic interface selection between a floating point or
an integer slider.
Although they belong to completely different widget families in GTK, the
interfaces are very similar, which is why they are grouped together here.

#### hl_gtk_slider_flt_new


```fortran
  function hl_gtk_slider_flt_new(vmin, vmax, step, vertical, initial_value, &
       & value_changed, data, digits, sensitive, tooltip, draw, length) &
       & result(slider)

    type(c_ptr) :: slider
    real(kind=c_double), intent(in) :: vmin, vmax, step
    integer(kind=c_int), intent(in), optional :: vertical
    real(kind=c_double), intent(in), optional :: initial_value
    type(c_funptr), optional :: value_changed
    type(c_ptr), optional :: data
    integer(kind=c_int), optional, intent(in) :: digits
    integer(kind=c_int), optional, intent(in) :: sensitive
    character(len=*), intent(in), optional:: tooltip
    integer(kind=c_int), intent(in), optional :: draw
    integer(kind=c_int), intent(in), optional :: length

```
 Floating point version of a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VMIN </td><td>  c_double </td><td>  required </td><td>  The minimum value for the slider

</td>
</tr>
<tr><td> VMAX </td><td>  c_double </td><td>  required </td><td>  The maximum value for the slider

</td>
</tr>
<tr><td> STEP </td><td>  c_double </td><td>  required </td><td>  The step for the slider.

</td>
</tr>
<tr><td> VERTICAL </td><td>  boolean </td><td>  optional </td><td>  if TRUE then a vertical slider is created
 		if FALSE or absent, then a horizontal silder is created.

</td>
</tr>
<tr><td> INITIAL_VALUE </td><td>  c_double </td><td>  optional </td><td>  Set the intial value of the slider

</td>
</tr>
<tr><td> VALUE_CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the
 		"value-changed" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass the the value_changed callback.

</td>
</tr>
<tr><td> DIGITS </td><td>  c_int </td><td>  optional </td><td>  Number of decimal places to show.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is created in the
 		sensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display.

</td>
</tr>
<tr><td> DRAW </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to suppress writing the
 		value.

</td>
</tr>
<tr><td> LENGTH </td><td>  c_int </td><td>  optional </td><td>  Set the length of the slider in pixels
</td>
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_slider_new

#### hl_gtk_slider_int_new


```fortran
  function hl_gtk_slider_int_new(imin, imax, vertical, initial_value, &
       & value_changed, data, sensitive, tooltip, draw, length) result(slider)

    type(c_ptr) :: slider
    integer(kind=c_int), intent(in) :: imin, imax
    integer(kind=c_int), intent(in), optional :: vertical
    integer(kind=c_int), intent(in), optional :: initial_value
    type(c_funptr), optional :: value_changed
    type(c_ptr), optional :: data
    integer(kind=c_int), optional, intent(in) :: sensitive
    character(len=*), intent(in), optional:: tooltip ! NB the C-type confuses generic interfaces.
    integer(kind=c_int), intent(in), optional :: draw
    integer(kind=c_int), intent(in), optional :: length

```
 Integer version of a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> IMIN </td><td>  c_int </td><td>  required </td><td>  The minimum value for the slider

</td>
</tr>
<tr><td> IMAX </td><td>  c_int </td><td>  required </td><td>  The maximum value for the slider

</td>
</tr>
<tr><td> VERTICAL </td><td>  boolean </td><td>  optional </td><td>  if TRUE then a vertical slider is created
 		if FALSE or absent, then a horizontal silder is created.

</td>
</tr>
<tr><td> INITIAL_VALUE </td><td>  c_int </td><td>  optional </td><td>  Set the intial value of the slider

</td>
</tr>
<tr><td> VALUE_CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the
 		"value-changed" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass the the value_changed callback.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is created in the
 		sensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display.

</td>
</tr>
<tr><td> DRAW </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to suppress writing the
 		value.

</td>
</tr>
<tr><td> LENGTH </td><td>  c_int </td><td>  optional </td><td>  Set the length of the slider in pixels
</td>
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_slider_new

#### hl_gtk_slider_get_value


```fortran
  function hl_gtk_slider_get_value(slider) result(val)

    real(kind=c_double) :: val
    type(c_ptr) :: slider

```
 Get the value of a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to read.
</td>
</tr></table>

 Note even for an integer slider we get a float value but there's
 no problem letting Fortran do the truncation

#### hl_gtk_slider_set_flt


```fortran
  subroutine hl_gtk_slider_set_flt(slider, val)

    type(c_ptr), intent(in) :: slider
    real(kind=c_double), intent(in) :: val

```
 Set a floating point value for a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to set.

</td>
</tr>
<tr><td> VAL </td><td>  c_double </td><td>  required </td><td>  The value to set.
</td>
</tr></table>

 This is usually accessed via the generic interface
 hl_gtk_slider_set_value. Note that since GTK implements all sliders
 as doubles, either type of value may be used to set any slider.

#### hl_gtk_slider_set_int


```fortran
  subroutine hl_gtk_slider_set_int(slider, val)

    type(c_ptr), intent(in) :: slider
    integer(kind=c_int), intent(in) :: val

```
 Set an integer value for a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to set.

</td>
</tr>
<tr><td> VAL </td><td>  c_int </td><td>  required </td><td>  The value to set.
</td>
</tr></table>

 This is usually accessed via the generic interface
 hl_gtk_slider_set_value. Note that since GTK implements all sliders
 as doubles, either type of value may be used to set any slider.

#### hl_gtk_slider_set_range


```fortran
  subroutine hl_gtk_slider_set_range(slider, lower, upper, step, digits)
    type(c_ptr), intent(in) :: slider
    real(kind=c_double), intent(in), optional :: lower, upper, step
    integer(kind=c_int), intent(in), optional :: digits

```
 Adjust the bounds of a slider


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to modify

</td>
</tr>
<tr><td> LOWER </td><td>  c_double </td><td>  optional </td><td>  The new lower bound

</td>
</tr>
<tr><td> UPPER </td><td>  c_double </td><td>  optional </td><td>  The new uppper bound

</td>
</tr>
<tr><td> STEP </td><td>  c_double </td><td>  optional </td><td>  The new step size.

</td>
</tr>
<tr><td> DIGITS </td><td>  c_int </td><td>  optional </td><td>  The new number of decimals.
</td>
</tr></table>

 **Note** This routine is not a generic interface as
 overloading requires that the interface be distinguishable by its
 required arguments, and it seems less annoying to have to convert to
 doubles or use a separate call than to specify an unchanged bound.

#### hl_gtk_slider_set_range_int


```fortran
  subroutine hl_gtk_slider_set_range_int(slider, lower, upper)
    type(c_ptr), intent(in) :: slider
    integer(kind=c_int), intent(in), optional :: lower, upper

```
 Adjust the bounds of a slider, integer values


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to modify

</td>
</tr>
<tr><td> LOWER </td><td>  c_int </td><td>  optional </td><td>  The new lower bound

</td>
</tr>
<tr><td> UPPER </td><td>  c_int </td><td>  optional </td><td>  The new uppper bound
</td>
</tr></table>

 **Note** This routine is not a generic interface as
 overloading requires that the interface be distinguishable by its
 required arguments, and it seems less annoying to use a separate
 call than to specify an unchanged bound.

#### hl_gtk_spin_button_flt_new


```fortran
  function hl_gtk_spin_button_flt_new(vmin, vmax, step, initial_value, &
       & value_changed, data, digits, sensitive, tooltip, wrap, &
       & focus_in_event, focus_out_event, data_focus_in, data_focus_out) &
       & result(spin_button)

    type(c_ptr) :: spin_button
    real(kind=c_double), intent(in) :: vmin, vmax, step
    real(kind=c_double), intent(in), optional :: initial_value
    type(c_funptr), optional :: value_changed
    type(c_ptr), optional :: data
    integer(kind=c_int), optional, intent(in) :: digits
    integer(kind=c_int), optional, intent(in) :: sensitive
    character(len=*), intent(in), optional:: tooltip ! NB the C-type confuses generic interfaces.
    integer(kind=c_int), intent(in), optional :: wrap
    type(c_funptr), optional :: focus_in_event, focus_out_event
    type(c_ptr), optional :: data_focus_in, data_focus_out

```
 Floating point version of a spin_button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VMIN </td><td>  c_double </td><td>  required </td><td>  The minimum value for the spin_button

</td>
</tr>
<tr><td> VMAX </td><td>  c_double </td><td>  required </td><td>  The maximum value for the spin_button

</td>
</tr>
<tr><td> STEP </td><td>  c_double </td><td>  required </td><td>  The step for the spin_button.

</td>
</tr>
<tr><td> INITIAL_VALUE </td><td>  c_double </td><td>  optional </td><td>  Set the intial value of the spin_button

</td>
</tr>
<tr><td> VALUE_CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the
 		"value-changed" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass the the value_changed callback.

</td>
</tr>
<tr><td> DIGITS </td><td>  c_int </td><td>  optional </td><td>  Number of decimal places to show.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is created in the
 		sensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display.

</td>
</tr>
<tr><td> WRAP </td><td>  boolean </td><td>  optional </td><td>  If set to TRUE then wrap around if limit is
 		exceeded

</td>
</tr>
<tr><td> FOCUS_OUT_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-out-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_OUT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_out_event
 		callback

</td>
</tr>
<tr><td> FOCUS_IN_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-in-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_IN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_in_event
 		callback
</td>
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_spin_button_new

#### hl_gtk_spin_button_int_new


```fortran
  function hl_gtk_spin_button_int_new(imin, imax, initial_value, &
       & value_changed, data, sensitive, tooltip, wrap, &
       & focus_in_event, focus_out_event, data_focus_in, data_focus_out) &
       & result(spin_button)

    type(c_ptr) :: spin_button
    integer(kind=c_int), intent(in) :: imin, imax
    integer(kind=c_int), intent(in), optional :: initial_value
    type(c_funptr), optional :: value_changed
    type(c_ptr), optional :: data
    integer(kind=c_int), optional, intent(in) :: sensitive
    character(len=*), intent(in), optional:: tooltip ! NB the C-type confuses generic interfaces.
    integer(kind=c_int), intent(in), optional :: wrap
    type(c_funptr), optional :: focus_in_event, focus_out_event
    type(c_ptr), optional :: data_focus_in, data_focus_out

```
 Integer version of a spin_button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> IMIN </td><td>  c_int </td><td>  required </td><td>  The minimum value for the spin_button

</td>
</tr>
<tr><td> IMAX </td><td>  c_int </td><td>  required </td><td>  The maximum value for the spin_button

</td>
</tr>
<tr><td> INITIAL_VALUE </td><td>  c_int </td><td>  optional </td><td>  Set the intial value of the spin_button

</td>
</tr>
<tr><td> VALUE_CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback function for the
 		"value-changed" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass the the value_changed callback.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is created in the
 		sensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display.

</td>
</tr>
<tr><td> WRAP </td><td>  boolean </td><td>  optional </td><td>  If set to TRUE then wrap around if limit is
 		exceeded

</td>
</tr>
<tr><td> FOCUS_OUT_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-out-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_OUT </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_out_event
 		callback

</td>
</tr>
<tr><td> FOCUS_IN_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "focus-in-event"
 		signal, this is a GDK event rather than a GTK signal, so the
 		call back is a function of 3 arguments returning gboolean.

</td>
</tr>
<tr><td> DATA_FOCUS_IN </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the focus_in_event
 		callback
</td>
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_spin_button_new

#### hl_gtk_spin_button_get_value


```fortran
  function hl_gtk_spin_button_get_value(spin_button) result(val)

    real(kind=c_double) :: val
    type(c_ptr) :: spin_button

```
 Get the value of a spin_button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SPIN_BUTTON </td><td>  c_ptr </td><td>  required </td><td>  The spin_button to read.
</td>
</tr></table>

 Note even for an integer spin_button we get a float value but there's
 no problem letting Fortran do the truncation

#### hl_gtk_spin_button_set_flt


```fortran
  subroutine hl_gtk_spin_button_set_flt(spin_button, val)

    type(c_ptr), intent(in) :: spin_button
    real(kind=c_double), intent(in) :: val

```
 Set a floating point value for a spin_button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SPIN_BUTTON </td><td>  c_ptr </td><td>  required </td><td>  The spin_button to set.

</td>
</tr>
<tr><td> VAL </td><td>  c_double </td><td>  required </td><td>  The value to set.
</td>
</tr></table>

 This is usually accessed via the generic interface
 hl_gtk_spin_button_set_value. Note that since GTK+ implements
 all spin buttons as double either type may be used for any button.

#### hl_gtk_spin_button_set_int


```fortran
  subroutine hl_gtk_spin_button_set_int(spin_button, val)

    type(c_ptr), intent(in) :: spin_button
    integer(kind=c_int), intent(in) :: val

```
 Set an integer value for a spin_button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SPIN_BUTTON </td><td>  c_ptr </td><td>  required </td><td>  The spin_button to set.

</td>
</tr>
<tr><td> VAL </td><td>  c_int </td><td>  required </td><td>  The value to set.
</td>
</tr></table>

 This is usually accessed via the generic interface
 hl_gtk_spin_button_set_value. Note that since GTK+ implements
 all spin buttons as double either type may be used for any button.

#### hl_gtk_spin_button_set_range


```fortran
  subroutine hl_gtk_spin_button_set_range(spin_button, lower, upper, &
       & step, digits)
    type(c_ptr), intent(in) :: spin_button
    real(kind=c_double), intent(in), optional :: lower, upper, step
    integer(kind=c_int), intent(in), optional :: digits

```
 Adjust the bounds of a spin box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to modify

</td>
</tr>
<tr><td> LOWER </td><td>  c_double </td><td>  optional </td><td>  The new lower bound

</td>
</tr>
<tr><td> UPPER </td><td>  c_double </td><td>  optional </td><td>  The new uppper bound

</td>
</tr>
<tr><td> STEP </td><td>  c_double </td><td>  optional </td><td>  The new step size.

</td>
</tr>
<tr><td> DIGITS </td><td>  c_int </td><td>  optional </td><td>  The new number of decimals.
</td>
</tr></table>

 **Note** This routine is not a generic interface as
 overloading requires that the interface be distinguishable by its
 required arguments, and it seems less annoying to have to convert to
 doubles or use a separate call than to specify an unchanged bound.

#### hl_gtk_spin_button_set_range_int


```fortran
  subroutine hl_gtk_spin_button_set_range_int(spin_button, lower, upper)
    type(c_ptr), intent(in) :: spin_button
    integer(kind=c_int), intent(in), optional :: lower, upper

```
 Adjust the bounds of a spin box, integer values


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SLIDER </td><td>  c_ptr </td><td>  required </td><td>  The slider to modify

</td>
</tr>
<tr><td> LOWER </td><td>  c_int </td><td>  optional </td><td>  The new lower bound

</td>
</tr>
<tr><td> UPPER </td><td>  c_int </td><td>  optional </td><td>  The new uppper bound
</td>
</tr></table>

 **Note** This routine is not a generic interface as
 overloading requires that the interface be distinguishable by its
 required arguments, and it seems less annoying to use a separate
 call than to specify an unchanged bound.


### ComboBox

This interface implements the GtkComboBoxText widget for making a chooser.
While this has more limited capabilities than the full GtkComboBox, it
is adequate for the vast majority of uses.

#### hl_gtk_combo_box_new


```fortran
  function hl_gtk_combo_box_new(has_entry, changed, data, initial_choices, &
       & sensitive, tooltip, active) result(cbox)

    type(c_ptr) :: cbox
    integer(kind=c_int), intent(in), optional :: has_entry
    type(c_funptr), optional :: changed
    type(c_ptr), intent(in), optional :: data
    character(len=*), dimension(:), intent(in), optional :: initial_choices
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), optional, intent(in) :: tooltip
    integer(kind=c_int), optional, intent(in) :: active

```
 Creator for the combobox.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> HAS_ENTRY </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to add an entry field.

</td>
</tr>
<tr><td> CHANGED </td><td>  c_funptr </td><td>  optional </td><td>  Callback routine for the "changed" signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data for the changed callback.

</td>
</tr>
<tr><td> INITIAL_CHOICES </td><td>  string() </td><td>  optional </td><td>  Initial list of choices.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display when the pointer is
 		held over the widget.

</td>
</tr>
<tr><td> ACTIVE </td><td>  c_int </td><td>  optional </td><td>  The initial active selection.
</td></tr></table>


#### hl_gtk_combo_box_add_text


```fortran
  subroutine hl_gtk_combo_box_add_text(cbox, text, index, at_start)

    type(c_ptr), intent(in) :: cbox
    character(kind=c_char), dimension(*), optional :: text
    integer(kind=c_int), intent(in), optional :: index
    integer(kind=c_int), intent(in), optional :: at_start

```
 Add a new choice to a combo box.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to modify.

</td>
</tr>
<tr><td> TEXT </td><td>  string </td><td>  required </td><td>  The text to add.

</td>
</tr>
<tr><td> INDEX </td><td>  c_int </td><td>  optional </td><td>  The location at which to add the text.

</td>
</tr>
<tr><td> AT_START </td><td>  boolean </td><td>  optional </td><td>  If set to TRUE and INDEX is not given
 		then add the text at the start of the list.
</td>
</tr></table>

 If neither INDEX nor AT_START is present the text is appended.

#### hl_gtk_combo_box_delete_single


```fortran
  subroutine hl_gtk_combo_box_delete_single(cbox, index)

    type(c_ptr), intent(in) :: cbox
    integer(kind=c_int), intent(in) :: index

```
 Delete a line from a combo box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to update

</td>
</tr>
<tr><td> INDEX </td><td>  c_int </td><td>  required </td><td>  The index of the choce to remove
</td>
</tr></table>

 Usually called via the generic hl_gtk_combo_box_delete interface.

#### hl_gtk_combo_box_delete_multi


```fortran
  subroutine hl_gtk_combo_box_delete_multi(cbox, index)

    type(c_ptr), intent(in) :: cbox
    integer(kind=c_int), dimension(:), intent(in) :: index

```
 Delete lines from a combo box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to update

</td>
</tr>
<tr><td> INDEX </td><td>  c_int() </td><td>  required </td><td>  The index of the choce to remove
</td>
</tr></table>

 Usually called via the generic hl_gtk_combo_box_delete interface.

#### hl_gtk_combo_box_delete_all


```fortran
  subroutine hl_gtk_combo_box_delete_all(cbox)

    type(c_ptr), intent(in) :: cbox

```
 Delete all lines from a combo box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to update
</td>
</tr></table>

 Usually called via the generic hl_gtk_combo_box_delete interface.

#### hl_gtk_combo_box_get_active


```fortran
  function hl_gtk_combo_box_get_active(cbox, text, ftext) result(index)

    integer(kind=c_int) :: index
    type(c_ptr), intent(in) :: cbox
    type(c_ptr), intent(out), optional :: text
    character(len=*), intent(out), optional :: ftext

```
 Get the selection from a combo box


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to query.

</td>
</tr>
<tr><td> TEXT </td><td>  c_ptr </td><td>  optional </td><td>  C pointer to the text.

</td>
</tr>
<tr><td> FTEXT </td><td>  fstring </td><td>  optional </td><td>  The string as a Fortran string.
</td></tr></table>


#### hl_gtk_combo_box_n_entries


```fortran
  function hl_gtk_combo_box_n_entries(cbox) result(count)
    integer(kind=c_int) :: count
    type(c_ptr), intent(in) :: cbox

```
 Find the number of entries in a combo box.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to query.
</td></tr></table>



### Dialogue

```fortran
use gtk_hl_dialog
```
The message dialogue provided is here because, the built-in message
dialogue GtkMessageDialog cannot be created without calling variadic
functions which are not compatible with Fortran, therefore this is
based around the plain GtkDialog family.
There are two functions provided, one; hl_gtk_message_dialog_new,
just creates a dialogue and the other; hl_gtk_message_dialog_show,
creates the dialogue and also displays it and returns the response.
Unless you need to add other non-standard buttons to the dialogue
it is easier to use  hl_gtk_message_dialog_show.

#### hl_gtk_message_dialog_new


```fortran
  function hl_gtk_message_dialog_new(message, button_set, title, type, &
       & parent) result(dialog)

    type(c_ptr) :: dialog
    character(len=*), dimension(:), intent(in) :: message
    integer(kind=c_int), intent(in) :: button_set
    character(kind=c_char), dimension(*), intent(in), optional :: title
    integer(kind=c_int), intent(in), optional :: type
    type(c_ptr), intent(in), optional :: parent

```
 A DIY version of the message dialogue, needed because both creators
 for the built in one are variadic and so not callable from Fortran.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MESSAGE </td><td>  string(n) </td><td>  required </td><td>  The message to display. Since this is
 		a string array, the C_NULL_CHAR terminations are provided
 		internally

</td>
</tr>
<tr><td> BUTTON_SET </td><td>  integer </td><td>  required </td><td>  The set of buttons to display, if
 		you need a set not in the GtkButtonsType enumerator, use
 		GTK_BUTTONS_NONE and then add buttons with
 		gtk_dialog_add_button to add buttons.

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.

</td>
</tr>
<tr><td> TYPE </td><td>  c_int </td><td>  optional </td><td>  Message type (a GTK_MESSAGE_ value)

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  An optional parent for the dialogue.
</td></tr></table>


#### hl_gtk_message_dialog_show


```fortran
  function hl_gtk_message_dialog_show(message, button_set, title, type, &
       & parent) result(resp)

    integer(kind=c_int) :: resp
    character(len=*), dimension(:), intent(in) :: message
    integer(kind=c_int), intent(in) :: button_set
    character(kind=c_char), dimension(*), intent(in), optional :: title
    integer(kind=c_int), intent(in), optional :: type
    type(c_ptr), intent(in), optional :: parent

```
 A DIY version of the message dialogue, needed because both creators
 for the built in one are variadic and so not callable from Fortran.
 This version runs the dialog as well as creating it.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MESSAGE </td><td>  string(n) </td><td>  required </td><td>  The message to display. Since this is
 		a string array, the C_NULL_CHAR terminations are provided
 		internally

</td>
</tr>
<tr><td> BUTTON_SET </td><td>  integer </td><td>  required </td><td>  The set of buttons to display (see
 		hl_gtk_message_dialog_new for details).

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.

</td>
</tr>
<tr><td> TYPE </td><td>  c_int </td><td>  optional </td><td>  Message type (a GTK_MESSAGE_ value)

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  An optional parent for the dialogue.
</td>
</tr></table>

 This version returns a response code, not a widget pointer.

#### hl_gtk_about_dialog_new


```fortran
  function hl_gtk_about_dialog_new(name, license, license_type, &
       & comments, authors, website, website_label, copyright, version, &
       & documenters, translators, artists, logo, parent) result(about)
    type(c_ptr) :: about
    character(kind=c_char, len=*), intent(in), optional :: name
    character(kind=c_char, len=*), intent(in), optional :: license
    integer(kind=c_int), intent(in), optional :: license_type
    character(kind=c_char, len=*), intent(in), optional :: comments
    character(len=*, kind=c_char), dimension(:), optional, target :: authors, &
         & documenters, artists
    character(kind=c_char, len=*), intent(in), optional :: website, &
         & website_label, translators, copyright, version
    type(c_ptr), intent(in), optional :: logo, parent

```
 A convenience interface for about dialogues.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> NAME </td><td>  string </td><td>  optional </td><td>  The name of the program etc.

</td>
</tr>
<tr><td> LICENCE </td><td>  string </td><td>  optional </td><td>  The license for the program.

</td>
</tr>
<tr><td> LICENCE_TYPE </td><td>  c_int </td><td>  optional </td><td>  Specify a license from the
 		GtkLicence enumerator. (Only valid in Gtk+ 3.0 and later)

</td>
</tr>
<tr><td> COMMENTS </td><td>  string </td><td>  optional </td><td>  A description of the program/library...

</td>
</tr>
<tr><td> AUTHORS </td><td>  string() </td><td>  optional </td><td>  A list of the authors.

</td>
</tr>
<tr><td> WEBSITE </td><td>  string </td><td>  optional </td><td>  The website.

</td>
</tr>
<tr><td> WEBSITE_LABEL </td><td>  string </td><td>  optional </td><td>  A label to describe the website.

</td>
</tr>
<tr><td> COPYRIGHT </td><td>  string </td><td>  optional </td><td>  The copyright message.

</td>
</tr>
<tr><td> VERSION </td><td>  string </td><td>  optional </td><td>  The version of the program.

</td>
</tr>
<tr><td> DOCUMENTERS </td><td>  string() </td><td>  optional </td><td>  The documentation authors.

</td>
</tr>
<tr><td> TRANSLATORS </td><td>  string </td><td>  optional </td><td>  The translators (N.B. unlike the
 		other credits, this is a single string).

</td>
</tr>
<tr><td> ARTISTS </td><td>  string() </td><td>  optional </td><td>  The artists involved.

</td>
</tr>
<tr><td> LOGO </td><td>  c_ptr </td><td>  optional </td><td>  A gdk_pixbuf with the project's logo.

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  The parent widget of the window.
</td></tr></table>

</td></tr></table>


#### hl_gtk_about_dialog_gtk_fortran


```fortran
  subroutine hl_gtk_about_dialog_gtk_fortran(parent)
    type(c_ptr), intent(in), optional :: parent

```
 A standard "About" dialogue for gtk-fortran


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  A parent widget for the dialogue.
</td></tr></table>




### File Choosers

```fortran
use gtk_hl_chooser
```
hl_gtk_file_chooser_button_new implements the GtkFileChooserButton
and its GtkFileChooser options in a convenient package.
hl_gtk_file_chooser_new and _show implement a more general chooser
dialogue via the file_chooser_widget (file_choose_dialog only has
variadic constructors). Unless you need to add extra items to the
dialog it is usually easiest to use the hl_gtk_file_chooser_show function.
Filters may be either patterns (e.g. '*.f90' or '2011*.lis') or mime types
(e.g. 'image/png' or 'text/*'). The constructors recognise the difference by
the presence or absence of a '/' character. Each filter is a
comma-separated list, which may contain any mixture of patterns and mime
types (e.g. '*.png,image/tiff,*.jpg'). If a name is not provided, then
the filter specification is used as the name.

#### hl_gtk_chooser_info


```fortran
  type, bind(c) :: hl_gtk_chooser_info
     type(c_ptr) :: chooser=C_NULL_PTR, chooser_sel_list=C_NULL_PTR
     type(c_ptr) :: chooser_curdir=C_NULL_PTR, fentry=C_NULL_PTR
     integer(kind=c_int) :: iselect=0
  end type hl_gtk_chooser_info

```
 These items must be shared between the file chooser widget and its event
 handler or the filter editor. They are passed to the signal handlers
 via the user data argument. Even though it's never used in the C code,
 it still has to be bind(c) otherwise c_loc() will croak on it.

#### hl_gtk_file_chooser_button_new


```fortran
  function hl_gtk_file_chooser_button_new(directory, title, &
       & width, show_hidden, initial_dir, current, &
       & initial_folder, initial_file, filter, filter_name, file_set, &
       & data, sensitive, tooltip) result(cbutton)

    type(c_ptr) :: cbutton
    integer(kind=c_int), intent(in), optional :: directory
    character(kind=c_char), dimension(*), optional, intent(in) :: title
    integer(kind=c_int), intent(in), optional :: width
    integer(kind=c_int), intent(in), optional :: show_hidden, current
    character(kind=c_char), dimension(*), optional, intent(in) :: &
         & initial_folder, initial_file, initial_dir
    character(len=*), dimension(:), intent(in), optional :: filter
    character(len=*), dimension(:), optional, intent(in) :: filter_name
    type(c_funptr), optional :: file_set
    type(c_ptr), optional :: data
    integer(kind=c_int), intent(in), optional :: sensitive
    character(kind=c_char), dimension(*), optional, intent(in) :: tooltip

```
 Bundled file chooser button


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DIRECTORY </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to select directories rather
 		than files.

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  A title for the button.

</td>
</tr>
<tr><td> WIDTH </td><td>  c_int </td><td>  optional </td><td>  A maximum number of characters to show.

</td>
</tr>
<tr><td> SHOW_HIDDEN </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to display hidden files.

</td>
</tr>
<tr><td> INITIAL_DIR </td><td>  string </td><td>  optional </td><td>  Use to start the search other than
 		in the current directory. (INITIAL_FOLDER is a deprecated
 		alias).

</td>
</tr>
<tr><td> CURRENT </td><td>  boolean </td><td>  optional </td><td>  Use to force start in current directory.

</td>
</tr>
<tr><td> INITIAL_FILE </td><td>  string </td><td>  optional </td><td>  An initial file selection.

</td>
</tr>
<tr><td> FILTER </td><td>  string() </td><td>  optional </td><td>  An initial list of filename patterns to
 		allow. Each filter is a comma-separated list.

</td>
</tr>
<tr><td> FILTER_NAME </td><td>  string() </td><td>  optional </td><td>  Names for the filters.

</td>
</tr>
<tr><td> FILE_SET </td><td>  f_funptr </td><td>  optional </td><td>  The callback routine for the "file-set"
 		signal.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to the file_Set callback.

</td>
</tr>
<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to make the widget start in an
 		insensitive state.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip to display when the pointer is
 		held over the widget.
</td></tr></table>


#### hl_gtk_file_chooser_new


```fortran
  function hl_gtk_file_chooser_new(chooser_info, cdir, directory, create, &
       & multiple, allow_uri, show_hidden, confirm_overwrite, title, &
       & initial_dir, current, initial_file, filter, filter_name, parent, &
       & all, wsize, edit_filters) result(dialog)

    type(c_ptr) :: dialog
    type(hl_gtk_chooser_info), intent(out), target :: chooser_info
    character(len=*), intent(out), optional :: cdir
    integer(kind=c_int), intent(in), optional :: directory, create, multiple
    integer(kind=c_int), intent(in), optional :: allow_uri, show_hidden
    integer(kind=c_int), intent(in), optional :: confirm_overwrite
    character(kind=c_char), dimension(*), intent(in), optional :: title, initial_dir, initial_file
    integer(kind=c_int), intent(in), optional :: current
    character(len=*), dimension(:), intent(in), optional :: filter
    character(len=*), dimension(:), intent(in), optional :: filter_name
    type(c_ptr), intent(in), optional :: parent
    integer(kind=c_int), intent(in), optional :: all
    integer(kind=c_int), intent(in), dimension(2), optional :: wsize
    integer(kind=c_int), intent(in), optional :: edit_filters

```
 Create a file chooser widget.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CHOOSER_INFO </td><td>  hl_gtk_chooser_info </td><td>  required </td><td>  IDs and flags of various
 		subwidgets needed to process the dialog actions.

</td>
</tr>
<tr><td> CDIR </td><td>  string </td><td>  optional </td><td>  The directory from which they were chosen.

</td>
</tr>
<tr><td> DIRECTORY </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to select directories
 		instead of files.

</td>
</tr>
<tr><td> CREATE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to prohibit creating new files.

</td>
</tr>
<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to allow the selection of
 		multiple files.

</td>
</tr>
<tr><td> ALLOW_URI </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to allow nonlocal selections.

</td>
</tr>
<tr><td> SHOW_HIDDEN </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to show hidden files.

</td>
</tr>
<tr><td> CONFIRM_OVERWRITE </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to request
 		confirmation of an overwrite (only used if CREATE
 		is TRUE).

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.

</td>
</tr>
<tr><td> INITIAL_DIR </td><td>  string </td><td>  optional </td><td>  Set the initial directory here instead
 		of the current directory.

</td>
</tr>
<tr><td> CURRENT </td><td>  boolean </td><td>  optional </td><td>  Use to force start in current directory.

</td>
</tr>
<tr><td> INITIAL_FILE </td><td>  string </td><td>  optional </td><td>  Set the initial file selection.

</td>
</tr>
<tr><td> FILTER </td><td>  string() </td><td>  optional </td><td>   The file selection filter. Elements
 		may either be patterns or mime types. Each filter is a
 		comma-separated list of patterns

</td>
</tr>
<tr><td> FILTER_NAME </td><td>  string() </td><td>  optional </td><td>  Names for the filters

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  Parent window for the dialogue.

</td>
</tr>
<tr><td> ALL </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to add an all-files filter pattern

</td>
</tr>
<tr><td> WSIZE </td><td>  c_int(2) </td><td>  optional </td><td>  Set the size for the dialog.

</td>
</tr>
<tr><td> EDIT_FILTERS </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to provide an entry window
 		to add extra filters.
</td></tr></table>


#### hl_gtk_file_chooser_show


```fortran
  function hl_gtk_file_chooser_show(files, cdir, directory, create, &
       & multiple, allow_uri, show_hidden, confirm_overwrite, title, &
       & initial_dir, current, initial_file, filter, filter_name, parent, &
       & all, wsize, edit_filters) result(isel)

    integer(kind=c_int) :: isel
    character(len=*), dimension(:), intent(out), allocatable :: files
    character(len=*), intent(out), optional :: cdir
    integer(kind=c_int), intent(in), optional :: directory, create, multiple
    integer(kind=c_int), intent(in), optional :: allow_uri, show_hidden
    integer(kind=c_int), intent(in), optional :: confirm_overwrite
    character(kind=c_char), dimension(*), intent(in), optional :: title, initial_dir, initial_file
    integer(kind=c_int), intent(in), optional :: current
    character(len=*), dimension(:), intent(in), optional :: filter
    character(len=*), dimension(:), intent(in), optional :: filter_name
    type(c_ptr), intent(in), optional :: parent
    integer(kind=c_int), intent(in), optional :: all
    integer(kind=c_int), intent(in), dimension(2), optional :: wsize
    integer(kind=c_int), intent(in), optional :: edit_filters

```
 Create and show a file chooser widget.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> FILES </td><td>  string() </td><td>  required </td><td>  The file or files selected.

</td>
</tr>
<tr><td> CDIR </td><td>  string </td><td>  optional </td><td>  The directory from which they were chosen.

</td>
</tr>
<tr><td> DIRECTORY </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to select directories
 		instead of files.

</td>
</tr>
<tr><td> CREATE </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to prohibit creating new files.

</td>
</tr>
<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to allow the selection of
 		multiple files.

</td>
</tr>
<tr><td> ALLOW_URI </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to allow nonlocal selections.

</td>
</tr>
<tr><td> SHOW_HIDDEN </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to show hidden files.

</td>
</tr>
<tr><td> CONFIRM_OVERWRITE </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to request
 		confirmation of an overwrite (only used if CREATE
 		is TRUE).

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.

</td>
</tr>
<tr><td> INITIAL_DIR </td><td>  string </td><td>  optional </td><td>  Set the initial directory here instead
 		of the current directory.

</td>
</tr>
<tr><td> CURRENT </td><td>  boolean </td><td>  optional </td><td>  Use to force start in current directory.

</td>
</tr>
<tr><td> INITIAL_FILE </td><td>  string </td><td>  optional </td><td>  Set the initial file selection.

</td>
</tr>
<tr><td> FILTER </td><td>  string() </td><td>  optional </td><td>   The file selection filter. Elements
 		may either be patterns or mime types. Each filter is a
 		comma-separated list of patterns

</td>
</tr>
<tr><td> FILTER_NAME </td><td>  string() </td><td>  optional </td><td>  Names for the filters

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  Parent window for the dialogue.

</td>
</tr>
<tr><td> ALL </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to add an all-files filter pattern

</td>
</tr>
<tr><td> WSIZE </td><td>  c_int(2) </td><td>  optional </td><td>  Set the size for the dialog.

</td>
</tr>
<tr><td> EDIT_FILTERS </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to proves an entry window
 		to add extra filters.
</td>
</tr></table>

 Returns TRUE if one or more files was selected, FALSE otherwise.

#### hl_gtk_chooser_resp_cb


```fortran
  subroutine hl_gtk_chooser_resp_cb(dialog, response, gdata) bind(c)

    type(c_ptr), value :: dialog
    integer(c_int), value :: response
    type(c_ptr), value :: gdata

```
 Callback for the "response" signal of the chooser


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DIALOG </td><td>  c_ptr </td><td>  required </td><td>  The dialog sending the response

</td>
</tr>
<tr><td> RESPONSE </td><td>  c_int </td><td>  required </td><td>  The response code.

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data used to return a select/cancel value
</td>
</tr></table>

 The application developer should never need to use this routine directly.

#### hl_gtk_chooser_filt_cb


```fortran
  subroutine hl_gtk_chooser_filt_cb(widget, gdata) bind(c)

    type(c_ptr), value :: widget
    type(c_ptr), value :: gdata

```
 Callback for the new filter entry.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIDGET </td><td>  c_ptr </td><td>  required </td><td>  The widget sending the signal

</td>
</tr>
<tr><td> GDATA </td><td>  c_ptr </td><td>  required </td><td>  User data used to return a select/cancel value
</td>
</tr></table>

 The application developer should never need to use this routine directly.


### Infobar

Convenience interface for the GtkInfoBar widget.
This is created because the routine for adding multiple buttons is
variadic, and setting the message involves several levels of indirection.

#### hl_gtk_info_bar_new


```fortran
  function hl_gtk_info_bar_new(buttons, ids, response, data_response, close, &
       & data_close, auto_show, type, default, horizontal, buttons_below) &
       & result(infobar)
    type(c_ptr) :: infobar
    character(len=*,kind=c_char), dimension(:), intent(in), optional :: buttons
    integer(kind=c_int), dimension(:), intent(in), optional :: ids
    type(c_funptr), optional :: response, close
    type(c_ptr), intent(in), optional :: data_response, data_close
    integer(kind=c_int), intent(in), optional :: auto_show, type, default
    integer(kind=c_int), intent(in), optional :: horizontal, buttons_below

```
 Create a new info bar.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> BUTTONS </td><td>  f_string() </td><td>  optional </td><td>  The buttons to add to the 

</td>
</tr>
<tr><td> IDS </td><td>  c_int() </td><td>  optional </td><td>  The response IDs for the buttons. If buttons are
 		specified and no IDS are given, then the button index is used.

</td>
</tr>
<tr><td> RESPONSE </td><td>  c_funptr </td><td>  optional </td><td>  The handler for a button pressed (has
 		an extra argument which is the button ID.

</td>
</tr>
<tr><td> DATA_RESPONSE </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to the response handler.

</td>
</tr>
<tr><td> CLOSE </td><td>  c_funptr </td><td>  optional </td><td>  The handler for closing the bar by a
 		key action.

</td>
</tr>
<tr><td> DATA_CLOSE </td><td>  c_ptr </td><td>  optional </td><td>  User data to pass to the close handler.

</td>
</tr>
<tr><td> AUTO_SHOW </td><td>  boolean </td><td>  optional </td><td>  Whether the info bar should be displayed
 		when its parent is shown by gtk_widget_show_all. Default=FALSE.

</td>
</tr>
<tr><td> TYPE </td><td>  c_int </td><td>  optional </td><td>  The initial message type.

</td>
</tr>
<tr><td> DEFAULT </td><td>  c_int </td><td>  optional </td><td>  Set the initial default response ID.

</td>
</tr>
<tr><td> HORIZONTAL </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to lay the buttons in a
 		row rather than a column.

</td>
</tr>
<tr><td> BUTTONS_BELOW </td><td>  boolean </td><td>  optional </td><td>  Set to TRUE to place the buttons
 		below the message rather than to the right.
</td></tr></table>


#### hl_gtk_info_bar_message


```fortran
  subroutine hl_gtk_info_bar_message(infobar, message, type, default, &
       & ids, state)
    type(c_ptr), intent(in) :: infobar
    character(kind=c_char), dimension(*), intent(in) :: message
    integer(kind=c_int), intent(in), optional :: type, default
    integer(kind=c_int), intent(in), optional, dimension(:) :: ids, state

```
 Show a message in an infobar


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> INFOBAR </td><td>  c_ptr </td><td>  required </td><td>  The infobar to update.

</td>
</tr>
<tr><td> MESSAGE </td><td>  c_str </td><td>  required </td><td>  The message to display.

</td>
</tr>
<tr><td> TYPE </td><td>  c_int </td><td>  optional </td><td>  The severity level of the message.

</td>
</tr>
<tr><td> DEFAULT </td><td>  c_int </td><td>  optional </td><td>  Set the default response ID.

</td>
</tr>
<tr><td> IDS </td><td>  c_int() </td><td>  optional </td><td>  Response IDs whose sensitivity will be set.

</td>
</tr>
<tr><td> STATE </td><td>  boolean() </td><td>  optional </td><td>  Sensitivity states of the IDS.
</td>
</tr></table>

 To set buttons to be sensitive or not, you must give BOTH ids
 and state, and they must be the same length.


### Assistant

```fortran
use gtk_hl_assistant
```
High-level interface to the GtkAssistant widget



#### hl_gtk_assistant_new


```fortran
  function hl_gtk_assistant_new(title, destroy, delete_event, data_destroy, &
       & data_delete_event, close, data_close, cancel, data_cancel, &
       & border, wsize, parent, icon, icon_file, &
       & icon_name, forward, data_forward) result(asstnt)

    type(c_ptr) :: asstnt
    character(kind=c_char), dimension(*), intent(in), optional :: title
    type(c_funptr), optional :: destroy, delete_event, close, cancel
    type(c_ptr), optional :: data_destroy, data_delete_event, data_close, &
         & data_cancel
    integer(kind=c_int), optional, intent(in) :: border
    integer(kind=c_int), optional, intent(in), dimension(2) :: wsize
    type(c_ptr), optional :: parent
    type(c_ptr), intent(in), optional :: icon
    character(kind=c_char), dimension(*), intent(in), optional :: icon_name, &
         & icon_file
    type(c_funptr), optional :: forward
    type(c_ptr), optional, intent(in) :: data_forward

```
 Higher level interface to make a GtkAssistant


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> TITLE </td><td>  String </td><td>  optional </td><td>  Title for the window

</td>
</tr>
<tr><td> DESTROY </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "destroy" signal

</td>
</tr>
<tr><td> DELETE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the "delete-event" signal

</td>
</tr>
<tr><td> CLOSE </td><td>  c_funptr </td><td>  optional </td><td>  Callback for when the assistant is completed

</td>
</tr>
<tr><td> CANCEL </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the Cancel operation.

</td>
</tr>
<tr><td> DATA_DESTROY </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the destroy
 		signal handler

</td>
</tr>
<tr><td> DATA_DELETE_EVENT </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the
 		delete_event signal handler

</td>
</tr>
<tr><td> DATA_CLOSE </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the close signal

</td>
</tr>
<tr><td> DATA_CANCEL </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the cancel signal.

</td>
</tr>
<tr><td> BORDER </td><td>  integer </td><td>  optional </td><td>  Size of the window border

</td>
</tr>
<tr><td> WSIZE </td><td>  integer(2) </td><td>  optional </td><td>  Size of the window

</td>
</tr>
<tr><td> PARENT </td><td>  c_ptr </td><td>  optional </td><td>  An optional parent window for the new window.

</td>
</tr>
<tr><td> ICON </td><td>  c_ptr </td><td>  optional  </td><td>  A GdkPixbuf containing the icon for the window.

</td>
</tr>
<tr><td> ICON_FILE </td><td>  String  </td><td>  optional  </td><td>  A file from which to read the icon for
 		the window.

</td>
</tr>
<tr><td> ICON_NAME </td><td>  String  </td><td>  optional  </td><td>  The name of a standard icon to use for
 		the window.

</td>
</tr>
<tr><td> FORWARD </td><td>  c_funptr </td><td>  optional </td><td>  A function to handle paging.

</td>
</tr>
<tr><td> DATA_FORWARD </td><td>  c_ptr </td><td>  optional </td><td>  Data for the paging function.
</td>
</tr></table>

 At most one way of setting the icon should be given, if more than one
 is specified the priority is ICON, ICON_FILE, ICON_NAME.

 If the CLOSE and/or CANCEL keys are not given then the DESTROY handler is
 used if available, otherwise a default that just destroys the widget.

#### hl_gtk_assistant_add_page


```fortran
  subroutine hl_gtk_assistant_add_page(asstnt, page, type, page_title, &
       & complete, position)

    type(c_ptr), intent(in) :: asstnt, page
    integer(kind=c_int), intent(in) :: type
    character(kind=c_char), dimension(*), intent(in), optional :: page_title
    integer(kind=c_int), intent(in), optional :: complete
    integer(kind=c_int), intent(in), optional :: position

```
 Add a page to a GtkAssistant


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ASSTNT </td><td>  c_ptr </td><td>  required </td><td>  The Assistant to which to add the page.

</td>
</tr>
<tr><td> PAGE </td><td>  c_ptr </td><td>  required </td><td>  The widget to add to the assistant.

</td>
</tr>
<tr><td> TYPE </td><td>  c_int </td><td>  required </td><td>  The type of page (from the GtkAssistantPageType
 		enumeration).

</td>
</tr>
<tr><td> PAGE_TITLE </td><td>  string </td><td>  optional </td><td>  A title for the page.

</td>
</tr>
<tr><td> COMPLETE </td><td>  boolean </td><td>  optional </td><td>  Can the use advance? (Default FALSE, unless
 		type is GTK_ASSISTANT_PAGE_INTRO, GTK_ASSISTANT_PAGE_CONFIRM,
 		or GTK_ASSISTANT_PAGE_SUMMARY).

</td>
</tr>
<tr><td> POSITION </td><td>  c_int </td><td>  optional </td><td>  The position of the page in the sequence
 		(Append the page if omitted).
</td>
</tr></table>

 N.B. Supplying handlers for actions within the page is the responsibility
 of the code creating the page. In particular, a page that is initially
 flagged as incomplete must have an action that sets the complete flag.

#### hl_gtk_assistant_get_current_page


```fortran
  function hl_gtk_assistant_get_current_page(asstnt, pageno) result(page)
    type(c_ptr) :: page
    type(c_ptr), intent(in) :: asstnt
    integer(kind=c_int), intent(out), optional :: pageno

```
 Return the current page of an assistant.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ASSTNT </td><td>  c_ptr </td><td>  required </td><td>  The assistant to query

</td>
</tr>
<tr><td> PAGENO </td><td>  int </td><td>  optional </td><td>  The page number of the current page.
</td>
</tr></table>

 The returns the widget of the current page. To get the page
 number only just use gtk_assistant_get_current_page,

#### hl_gtk_assistant_set_page_complete


```fortran
  subroutine hl_gtk_assistant_set_page_complete(asstnt, state, &
       & page, pageno)

    type(c_ptr), intent(in) :: asstnt
    integer(kind=c_int), intent(in) :: state
    type(c_ptr), intent(in), optional :: page
    integer(kind=c_int), intent(in), optional :: pageno

```
 Set the completion state of a page of an assistant


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ASSTNT </td><td>  c_ptr </td><td>  required </td><td>  The assistant with the page.

</td>
</tr>
<tr><td> STATE </td><td>  boolean </td><td>  required </td><td>  The completion state.

</td>
</tr>
<tr><td> PAGE </td><td>  c_ptr </td><td>  optional </td><td>  The page whose state is to be set.

</td>
</tr>
<tr><td> PAGENO </td><td>  c_int </td><td>  optional </td><td>  The page number to set.
</td>
</tr></table>

 If neither PAGE nor PAGENO is given then the current page is used.

#### hl_gtk_assistant_destroy


```fortran
  subroutine hl_gtk_assistant_destroy(widget, data) bind(c)
    type(c_ptr), value :: widget, data

```
 Default callback for the destroy signal, also for cancel and close.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIDGET </td><td>  c_ptr </td><td>  required </td><td>  The widget to destroy

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  required </td><td>  Data passed to the callback, not used.
</td></tr></table>

```fortran
use gtk_hl_assistant
```

### Misc utility functions

```fortran
use gtk_hl_misc
```
Assorted functions and subroutines that don't fit anywhere else.

#### hl_gtk_bin_set_label_markup


```fortran
  subroutine hl_gtk_bin_set_label_markup(widget, label)
    type(c_ptr) :: widget
    character(kind=c_char), dimension(*), intent(in) :: label

```
 Add a markup label to a button or menu item.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIDGET </td><td>  c_ptr </td><td>  required </td><td>  The widget to update.

</td>
</tr>
<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The new label string.
</td></tr></table>


#### hl_gtk_separator_new


```fortran
  function hl_gtk_separator_new(vertical) result(spacer)
    type(c_ptr) :: spacer
    integer(kind=c_int), intent(in), optional :: vertical

```
 A Version-independent separator.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VERTICAL </td><td>  boolean  </td><td>  optional  </td><td>  Set to TRUE to make
 		a vertical separator.
</td></tr></table>




### Accelerator

A convenience function to add an accelerator to a widget (button or
menu item). 

#### hl_gtk_widget_add_accelerator


```fortran
  subroutine hl_gtk_widget_add_accelerator(widget, signal, accel_group, &
       & accel_key, accel_mods, accel_flags)
    type(c_ptr), intent(in) :: widget
    character(kind=c_char), dimension(*), intent(in) :: signal
    type(c_ptr), intent(in) :: accel_group
    character(kind=c_char), dimension(*), intent(in) :: accel_key
    integer(kind=c_int), intent(in), optional :: accel_mods, accel_flags
    
```
 Add an accelerator to a widget (just saves a lot of code duplication)


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIDGET </td><td>  c_ptr </td><td>  required </td><td>  The widget with which the accelerator is
 		associated.

</td>
</tr>
<tr><td> SIGNAL </td><td>  string </td><td>  required </td><td>  The signal with which the accelerator is
 		associated

</td>
</tr>
<tr><td> ACCEL_GROUP </td><td>  c_ptr </td><td>  required </td><td>  The accelerator group to which the
 		accelerator belongs (must have been created and added to
 		the top-level window).

</td>
</tr>
<tr><td> ACCEL_KEY </td><td>  string </td><td>  required </td><td>  The key name to use for the accelerator

</td>
</tr>
<tr><td> ACCEL_MODS </td><td>  c_int </td><td>  optional </td><td>  The key modifiers for the accelerator,
 		This defaults to GDK_CONTROL_MASK, set it to 0 to use the
 		unmodified key.

</td>
</tr>
<tr><td> ACCEL_FLAGS </td><td>  c_int </td><td>  optional </td><td>  Flags for the accelerator, if not present
 		then GTK_ACCEL_VISIBLE, is used (to hide the accelerator,
 		use ACCEL_FLAGS=0).
</td></tr></table>


