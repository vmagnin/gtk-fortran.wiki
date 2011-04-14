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

#### hl_gtk_entry_get_text

      subroutine hl_gtk_entry_get_text(entry, text, status)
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

### Sliders and Spin buttons

GTK sliders and spin buttons use floating point values, the HL interface
implements an automatic interface selection between a floating point or
an integer slider.

Although they belong to completely different widget families in GTK, the
interfaces are very similar, which is why they are grouped together here.
#### hl_gtk_slider_flt_new

      function hl_gtk_slider_flt_new(vmin, vmax, step, vertical, initial_value, &
           & value_changed, data, digits, sensitive, tooltip, draw, length) &
           & result(slider)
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

      function hl_gtk_slider_int_new(imin, imax, vertical, initial_value, &
           & value_changed, data, sensitive, tooltip, draw, length) result(slider)
 Floating point version of a slider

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

      function hl_gtk_slider_get_value(slider) result(val)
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

      subroutine hl_gtk_slider_set_flt(slider, val)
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

 This is usually accessed via the generic interface hl_gtk_slider_set_value

#### hl_gtk_slider_set_int

      subroutine hl_gtk_slider_set_int(slider, val)
 Set a floating point value for a slider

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

 This is usually accessed via the generic interface hl_gtk_slider_set_value

#### hl_gtk_spin_button_flt_new

      function hl_gtk_spin_button_flt_new(vmin, vmax, step, initial_value, &
           & value_changed, data, digits, sensitive, tooltip, wrap) &
           & result(spin_button)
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
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_spin_button_new

#### hl_gtk_spin_button_int_new

      function hl_gtk_spin_button_int_new(imin, imax, initial_value, &
           & value_changed, data, sensitive, tooltip, wrap) result(spin_button)
 Floating point version of a spin_button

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
</tr></table>

 This routine is usually called via its generic interface
 hl_gtk_spin_button_new

#### hl_gtk_spin_button_get_value

      function hl_gtk_spin_button_get_value(spin_button) result(val)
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

      subroutine hl_gtk_spin_button_set_flt(spin_button, val)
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

 This is usually accessed via the generic interface hl_gtk_spin_button_set_value

#### hl_gtk_spin_button_set_int

      subroutine hl_gtk_spin_button_set_int(spin_button, val)
 Set a floating point value for a spin_button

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

 This is usually accessed via the generic interface hl_gtk_spin_button_set_value

### Multi-line text box

This is based around the GtkTextView widget family. The HL interface hides
the text buffer from the user, except in some callbacks where the signal
is attached to the buffer not the view.

If you do need to access the text buffer directly it can be obtained with
the gtk_text_view_get_buffer function, or it can be returned via the optional
BUFFER argument to the constructor.
#### hl_gtk_text_view_new

      function hl_gtk_text_view_new(scroll, editable, changed, data_changed, &
           & insert_text, data_insert_text, delete_range, data_delete_range, &
           & initial_text, sensitive, tooltip, ssize, buffer) result(view)
 A multiline text edit widget

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  optional </td><td>  A scrolled window in which the text editor
 		is placed. If it is present, then it must be used used for packing the
 		widget into your application. If it is not used, then scroll bars
 		will not be added if the text goes beyond the edge of the box.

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
<tr><td> DATA_DELETE_RANGE </td><td>  c_ptr </td><td>  optional </td><td>  User data for the delete-range callback.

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
<tr><td> BUFFER </td><td>  c_ptr </td><td>  optional </td><td>  Variable to return the buffer pointer/
</td>
</tr></table>

 NOTE -- The insert-text and delete-range callbacks take extra arguments. They
 are called before the buffer is actually modified. The changed callback is called
 after the change.

#### hl_gtk_text_view_insert

      subroutine hl_gtk_text_view_insert(view, text, line, column, replace, &
           & at_cursor, buffer)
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
</table>

#### hl_gtk_text_view_delete

      subroutine hl_gtk_text_view_delete(view, line, column, n_chars, n_lines, &
           & buffer)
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

      subroutine hl_gtk_text_view_get_text(view, text, start_line, start_column, &
           & end_line, end_column, hidden, buffer)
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

      function hl_gtk_text_view_get_cursor(view, buffer) result(ipos)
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

      function hl_gtk_text_view_get_selection(view, s_start, s_end, buffer) &
           & result(issel)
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

      function hl_gtk_text_view_get_modified(view) result(ismod)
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

      subroutine hl_gtk_text_view_set_modified(view, state)
 Set/clear the modified flag on the text buffer of a text view

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> VIEW </td><td>  c_ptr </td><td>  required </td><td>  The text view to set

</td>
</tr>
<tr><td> STATE </td><td>  boolean </td><td>  required </td><td>  The state to set the flag to.
</table>

#### hl_gtk_text_view_get_info

      subroutine hl_gtk_text_view_get_info(view, nlines, nchars, ncline, buffer)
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
</table>

### ComboBox

This interface implements the GtkComboBoxText widget for making a chooser.
While this has more limited capabilities than the full GtkComboBox, it
is adequate for the vast majority of uses.

#### hl_gtk_combo_box_new

      function hl_gtk_combo_box_new(has_entry, changed, data, initial_choices, &
           & sensitive, tooltip) result(cbox)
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
</table>

#### hl_gtk_combo_box_add_text

      subroutine hl_gtk_combo_box_add_text(cbox, text, index, at_start)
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

#### hl_gtk_combo_box_delete

      subroutine hl_gtk_combo_box_delete(cbox, index)
 Delete a line from a combo box

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CBOX </td><td>  c_ptr </td><td>  required </td><td>  The combo box to update

</td>
</tr>
<tr><td> INDEX </td><td>  c_int </td><td>  required </td><td>  The index of the choce to remove
</table>

#### hl_gtk_combo_box_get_active

      function hl_gtk_combo_box_get_active(cbox, text, ftext) result(index)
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
</table>
