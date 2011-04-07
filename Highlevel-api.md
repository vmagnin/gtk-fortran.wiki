## GtkFortran High Level API

### Window

#### hl\_gtk\_window\_new

<br><pre>
  function hl_gtk_window_new(title, destroy, delete_event, data_destroy, &
       & data_delete_event, border, wsize, sensitive) result(win)
</pre><br>

 Higher-level interface to make a gtk\_window

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> TITLE </td><td>  String </td><td>  optional </td><td>  Title for the window
\\
</td></tr>/n<tr><td> DESTROY </td><td>  c\_funptr </td><td>  optional </td><td>  Callback for the "destroy" signal
\\
</td></tr>/n<tr><td> DELETE\_EVENT </td><td>  c\_funptr </td><td>  optional </td><td>  Callback for the "delete-event" signal
\\
</td></tr>/n<tr><td> DATA\_DESTROY </td><td>  c\_ptr </td><td>  optional </td><td>  Data to be passed to the destroy
 		signal handler
\\
</td></tr>/n<tr><td> DATA\_DELETE\_EVENT </td><td>  c\_ptr </td><td>  optional </td><td>  Data to be passed to the
 		delete\_event signal handler
\\
</td></tr>/n<tr><td> BORDER </td><td>  integer </td><td>  optional </td><td>  Size of the window border
\\
</td></tr>/n<tr><td> WSIZE </td><td>  integer(2) </td><td>  optional </td><td>  Size of the window
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.
</table>
### Buttons

#### hl\_gtk\_button\_new

<br><pre>
  function hl_gtk_button_new(label, clicked, data, tooltip, sensitive) &
       & result(but)
</pre><br>

 Higher-level button

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label on the button
\\
</td></tr>/n<tr><td> CLICKED </td><td>  c\_funptr </td><td>  optional </td><td>  callback routine for the "clicked" signal
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to be passed to the clicked callback
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  tooltip to be displayed when the pointer
 		is held over the button.
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.
</table>
#### hl\_gtk\_check\_button\_new

<br><pre>
  function hl_gtk_check_button_new(label, toggled, data, tooltip, &
       & initial_state, sensitive) result(but)
</pre><br>

 Higher level check box.

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LABEL </td><td>  string </td><td>  required </td><td>   The label on the button.
\\
</td></tr>/n<tr><td> TOGGLED </td><td>  c\_funptr </td><td>  optional </td><td>  Callback function for the "toggled" signal.
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to pass to/from the toggled callback.
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the check\_button.
\\
</td></tr>/n<tr><td> INITIAL\_STATE </td><td>  integer </td><td>  optional </td><td>  set the initial state of the
               check\_button.
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.
</table>
#### hl\_gtk\_radio\_button\_new

<br><pre>
  function hl_gtk_radio_button_new(group, label, toggled, data, tooltip, &
       & sensitive) result(but)
</pre><br>

 Radio button

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> GROUP </td><td>  c\_ptr </td><td>  required </td><td>  The group to which the button belongs.
 		This is an INOUT argument so it must be a variable
 		of type(c\_ptr). To start a new group (menu) initialize
 		the variable to NULL, to add a new button use the value
 		returned from the last call to hl\_gtk\_radio\_button\_new. This
 		is the variable which you use to do things like setting the
 		selection.
\\
</td></tr>/n<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label for the button.
\\
</td></tr>/n<tr><td> TOGGLED </td><td>  c\_funptr </td><td>  optional </td><td>  call back to be executed when the
 		button is toggled
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to pass to/from the "toggled" callback.
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the radio button
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.
</table>
#### hl\_gtk\_radio\_group\_set\_select

<br><pre>
  subroutine hl_gtk_radio_group_set_select(group, index)
</pre><br>

 Set the indexth button of a radio group

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> GROUP </td><td>  c\_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu
\\
</td></tr>/n<tr><td> INDEX </td><td>  integer </td><td>  required </td><td>  The index of the button to set
 		(starting from the first as 0).
</table>
#### hl\_gtk\_radio\_group\_get\_select

<br><pre>
  function hl_gtk_radio_group_get_select(group) result(index)
</pre><br>

 Find the selected button in a radio group.

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> GROUP </td><td>  c\_ptr </td><td>  required </td><td>  The group of the last button added to
 		the radio menu
</table>
### Text Entry

#### hl\_gtk\_entry\_new

<br><pre>
  function hl_gtk_entry_new(len, editable, activate, data, tooltip, value, &
       & sensitive) result(entry)
</pre><br>

 Higher level text entry box

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LEN </td><td>  integer </td><td>  optional </td><td>  The maximum length of the entry field.
\\
</td></tr>/n<tr><td> EDITABLE </td><td>  boolean </td><td>  optional </td><td>  whether the entry box can be edited
 		by the user
\\
</td></tr>/n<tr><td> ACTIVATE </td><td>  c\_funptr </td><td>  optional </td><td>  Callback function for the "activate" signal
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to be passed to the activate callback
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  tooltip to be displayed when the pointer
 		is held over the button.
\\
</td></tr>/n<tr><td> VALUE </td><td>  string </td><td>  optional </td><td>  An initial value for the entry box.
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget should initially
 		be sensitive or not.
</table>
### List1

This is a single column list based on the GtkTreeView widget system.
#### hl\_gtk\_list1\_new

<br><pre>
  function hl_gtk_list1_new(scroll, width, changed, data, multiple, &
       & sensitive, tooltip, title, height) result(list)
</pre><br>

 A single column selectable list based on the GTK Tree View

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> SCROLL </td><td>  c\_ptr </td><td>  required </td><td>  The scroll box containing the list
 		(used for packing etc.)
\\
</td></tr>/n<tr><td> WIDTH </td><td>  integer </td><td>  optional </td><td>  The width of the displayed column.
\\
</td></tr>/n<tr><td> CHANGED </td><td>  c\_funptr </td><td>  optional </td><td>  Callback function for the "changed"
           signal to the associated selection object.
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to be passed to/from the callback.
\\
</td></tr>/n<tr><td> MULTIPLE </td><td>  boolean </td><td>  optional </td><td>  Whether multiple selections are allowed.
\\
</td></tr>/n<tr><td> SENSITIVE </td><td>  boolean </td><td>  optional </td><td>  Whether the widget is intially sensitive.
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  Tooltip for the widget
\\
</td></tr>/n<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the visible column.
\\
</td></tr>/n<tr><td> HEIGHT </td><td>  integer </td><td>  optional </td><td>  The height of the display (this is
            actually the height of the scroll box).
</table>
#### hl\_gtk\_list1\_ins

<br><pre>
  subroutine hl_gtk_list1_ins(list, text, row)
</pre><br>

 Insert a row into a list

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LIST </td><td>  c\_ptr </td><td>  required </td><td>  The list to insert to.
\\
</td></tr>/n<tr><td> TEXT </td><td>  string </td><td>  required </td><td>  The text to insert.
\\
</td></tr>/n<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row at which to insert the text
 		(omit to append)
</table>
#### hl\_gtk\_list1\_rem

<br><pre>
  subroutine hl_gtk_list1_rem(list, row)
</pre><br>

 Remove a row or clear a list

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LIST </td><td>  c\_ptr </td><td>  required </td><td>  The list to modify
\\
</td></tr>/n<tr><td> ROW </td><td>  integer </td><td>  optional </td><td>  The row to remove, if absent clear the list
</table>
#### hl\_gtk\_list1\_get\_selections

<br><pre>
  function hl_gtk_list1_get_selections(list, indices, selection) result(count)
</pre><br>

 Get the indices of the selected rows

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> LIST </td><td>  c\_ptr </td><td>  required </td><td>  The list whose selections are to be found.
\\
</td></tr>/n<tr><td> INDICES </td><td>  integer </td><td>  optional </td><td>  An allocatable array to return the
 		list of selections. (If count = 0 it will not be allocated).
 		If this argument is not given, then the number of
 		selected rows is returned.
\\
</td></tr>/n<tr><td> SELECTION </td><td>  c\_ptr </td><td>  optional </td><td>  A selection. If this is given then LIST
           is ignored. This is most often used in the callback routine
           for the changed signal when that needs to find which element(s)
           are selected.
</td></tr></table>

 Returns the number of selections.
### Pulldown Menu

#### hl\_gtk\_menu\_new

<br><pre>
  function hl_gtk_menu_new(orientation) result(menu)
</pre><br>

 Menu initializer (mainly for consistency)

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> ORIENTATION </td><td>  integer </td><td>  optional </td><td>  Whether to lay out the top level
 		horizontaly or vertically.
</table>
#### hl\_gtk\_menu\_submenu\_new

<br><pre>
  function hl_gtk_menu_submenu_new(menu, label, tooltip, pos) result(submenu)
</pre><br>

 Make a submenu node

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> MENU </td><td>  c\_ptr </td><td>  required </td><td>   The parent of the submenu
\\
</td></tr>/n<tr><td> LABEL </td><td>  string </td><td>  required </td><td>  The label of the submenu
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the submenu.
\\
</td></tr>/n<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)
</table>
#### hl\_gtk\_menu\_item\_new

<br><pre>
  function hl_gtk_menu_item_new(menu, label, activate, data, tooltip, pos) &
       & result(item)
</pre><br>

 Make a menu item or separator

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> MENU </td><td>  c\_ptr </td><td>  required </td><td>  The parent menu.
\\
</td></tr>/n<tr><td> LABEL </td><td>  string </td><td>  optional </td><td>  The label for the menu, if absent then insert
 		a separator.
\\
</td></tr>/n<tr><td> ACTIVATE </td><td>  c\_funptr </td><td>  optional </td><td>  The callback function for the
 		activate signal
\\
</td></tr>/n<tr><td> DATA </td><td>  c\_ptr </td><td>  optional </td><td>  Data to pass to the callback.
\\
</td></tr>/n<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  A tooltip for the menu item.
\\
</td></tr>/n<tr><td> POS </td><td>  integer </td><td>  optional </td><td>  The position at which to insert the item
 		(omit to append)
</table>
### Progress Bar

#### hl\_gtk\_progress\_bar\_new

<br><pre>
  function hl_gtk_progress_bar_new(orientation, step) result(bar)
</pre><br>

 Intializer for a progress bar

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> ORIENTATION </td><td>  integer </td><td>  optional </td><td>  The orientation of the bar.
\\
</td></tr>/n<tr><td> STEP </td><td>  double </td><td>  optional </td><td>  The fractional step to advance when
 		pulsing the bar
</table>
#### hl\_gtk\_progress\_bar\_set\_f

<br><pre>
  subroutine hl_gtk_progress_bar_set_f(bar, val, string, text)
</pre><br>

 Set the value of a progress bar (fraction or pulse)

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> BAR </td><td>  c\_ptr </td><td>  required </td><td>  The bar to set
\\
</td></tr>/n<tr><td> VAL </td><td>  double </td><td>  optional </td><td>  The value to set. If absent, the bar is pulsed
\\
</td></tr>/n<tr><td> STRING </td><td>  boolean </td><td>  optional </td><td>  Whether to put a string on the bar.
\\
</td></tr>/n<tr><td> TEXT </td><td>  string </td><td>  optional </td><td>  Text to put in the bar, (overrides STRING)
</td></tr></table>

 This routine is normally accessed via the generic interface
 hl\_gtk\_progress\_bar
#### hl\_gtk\_progress\_bar\_set\_ii

<br><pre>
  subroutine hl_gtk_progress_bar_set_ii(bar, val, maxv, string, text)
</pre><br>

 Set the value of a progress bar (n of m)

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> BAR </td><td>  c\_ptr </td><td>  required </td><td>  The bar to set
\\
</td></tr>/n<tr><td> VAL </td><td>  int </td><td>  required </td><td>  The value to set.
\\
</td></tr>/n<tr><td> MAXV </td><td>  int </td><td>  required </td><td>  The maximum value for the bar
\\
</td></tr>/n<tr><td> STRING </td><td>  boolean </td><td>  optional </td><td>  Whether to put a string on the bar.
\\
</td></tr>/n<tr><td> TEXT </td><td>  string </td><td>  optional </td><td>  Text to put in the bar, (overrides STRING)
</td></tr></table>

 This routine is normally accessed via the generic interface
 hl\_gtk\_progress\_bar
### Dialogue

The message dialogue provided is here because, the built-in message
dialogue GtkMessageDialog cannot be created without calling variadic
functions which are not compatible with Fortran, therefore this is
based around the plain GtkDialog family. 
#### hl\_gtk\_message\_dialog\_show

<br><pre>
  function hl_gtk_message_dialog_show(message, button_set, title) &
       & result(resp)
</pre><br>

 A DIY version of the message dialogue, needed because both creators
 for the built in one are variadic and so not callable from Fortran.

<table>
<tr><td>Argument </td><td> Type </td><td> Required? </td><td> Description
\\
</td></tr>/n<tr><td> MESSAGE </td><td>  string(n) </td><td>  required </td><td>  The message to display. Since this is
 		a string array, the CNULL terminations are provided internally
\\
</td></tr>/n<tr><td> BUTTON\_SET </td><td>  integer </td><td>  required </td><td>  The set of buttons to display
\\
</td></tr>/n<tr><td> TITLE </td><td>  string </td><td>  optional </td><td>  Title for the window.
</td></tr></table>

 The return value is the response code, not the widget.
