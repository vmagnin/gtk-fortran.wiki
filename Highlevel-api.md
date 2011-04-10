## GtkFortran High Level API

### Window

#### hl_gtk_window_new

      function hl_gtk_window_new(title, destroy, delete_event, data_destroy, &
           & data_delete_event, border, wsize, sensitive) result(win)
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
</table>
### Buttons

#### hl_gtk_button_new

      function hl_gtk_button_new(label, clicked, data, tooltip, sensitive) &
           & result(but)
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
</table>
#### hl_gtk_check_button_new

      function hl_gtk_check_button_new(label, toggled, data, tooltip, &
           & initial_state, sensitive) result(but)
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
</table>
#### hl_gtk_radio_button_new

      function hl_gtk_radio_button_new(group, label, toggled, data, tooltip, &
           & sensitive) result(but)
 Radio button

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group to which the button belongs.
 		This is an INOUT argument so it must be a variable
 		of type(c_ptr). To start a new group (menu) initialize
 		the variable to NULL, to add a new button use the value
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
</table>
#### hl_gtk_radio_group_set_select

      subroutine hl_gtk_radio_group_set_select(group, index)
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
</table>
#### hl_gtk_radio_group_get_select

      function hl_gtk_radio_group_get_select(group) result(index)
 Find the selected button in a radio group.

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> GROUP </td><td>  c_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu
</table>
### Text Entry

#### hl_gtk_entry_new

      function hl_gtk_entry_new(len, editable, activate, data, tooltip, value, &
           & sensitive) result(entry)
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
<tr><td> DATA </td><td>  c_ptr </td><td>  optional </td><td>  Data to be passed to the activate callback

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
</table>
### List1

This is a single column list based on the GtkTreeView widget system.
#### hl_gtk_list1_new

      function hl_gtk_list1_new(scroll, width, changed, data, multiple, &
           & sensitive, tooltip, title, height) result(list)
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
</table>
#### hl_gtk_list1_ins

      subroutine hl_gtk_list1_ins(list, text, row)
 Insert a row into a list

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to insert to.

</td>
</tr>
<tr><td> TEXT </td><td>  string </td><td>  required </td><td>  The text to insert.

</td>
</tr>
<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row at which to insert the text
 		(omit to append)
</table>
#### hl_gtk_list1_rem

      subroutine hl_gtk_list1_rem(list, row)
 Remove a row or clear a list

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> LIST </td><td>  c_ptr </td><td>  required </td><td>  The list to modify

</td>
</tr>
<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row to remove, if absent clear the list
</table>
#### hl_gtk_list1_get_selections

      function hl_gtk_list1_get_selections(list, indices, selection) result(count)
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
### Pulldown Menu

#### hl_gtk_menu_new

      function hl_gtk_menu_new(orientation) result(menu)
 Menu initializer (mainly for consistency)

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ORIENTATION </td><td>  integer </td><td>  optional </td><td>  Whether to lay out the top level
 		horizontaly or vertically.
</table>
#### hl_gtk_menu_submenu_new

      function hl_gtk_menu_submenu_new(menu, label, tooltip, pos) result(submenu)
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
</table>
#### hl_gtk_menu_item_new

      function hl_gtk_menu_item_new(menu, label, activate, data, tooltip, pos) &
           & result(item)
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
</table>
### Progress Bar

#### hl_gtk_progress_bar_new

      function hl_gtk_progress_bar_new(vertical, reversed, step) result(bar)
 Intializer for a progress bar

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> ORIENTATION </td><td>  integer </td><td>  optional </td><td>  The orientation of the bar.

</td>
</tr>
<tr><td> STEP </td><td>  double </td><td>  optional </td><td>  The fractional step to advance when
 		pulsing the bar
</table>
#### hl_gtk_progress_bar_set_f

      subroutine hl_gtk_progress_bar_set_f(bar, val, string, text)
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
 hl_gtk_progress_bar
#### hl_gtk_progress_bar_set_ii

      subroutine hl_gtk_progress_bar_set_ii(bar, val, maxv, string, text)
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
 hl_gtk_progress_bar
### Dialogue

The message dialogue provided is here because, the built-in message
dialogue GtkMessageDialog cannot be created without calling variadic
functions which are not compatible with Fortran, therefore this is
based around the plain GtkDialog family. 
#### hl_gtk_message_dialog_show

      function hl_gtk_message_dialog_show(message, button_set, title) &
           & result(resp)
 A DIY version of the message dialogue, needed because both creators
 for the built in one are variadic and so not callable from Fortran.

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MESSAGE </td><td>  string(n) </td><td>  required </td><td>  The message to display. Since this is
 		a string array, the CNULL terminations are provided internally

</td>
</tr>
<tr><td> BUTTON_SET </td><td>  integer </td><td>  required </td><td>  The set of buttons to display

</td>
</tr>
<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.
</td>
</tr></table>

 The return value is the response code, not the widget.
### Box

A simplified way to make vertical or horizontal boxes
This was added because the gtk_box_pack_start_defaults
procedure is removed from GTK3.x
#### hl_gtk_box_new

      function hl_gtk_box_new(horizontal, homogeneous, spacing) result(box)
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
</table>
#### hl_gtk_box_pack

      subroutine hl_gtk_box_pack(box, child, expand, fill, padding, atend)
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
</table>
