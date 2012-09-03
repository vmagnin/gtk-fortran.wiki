## GtkFortran High Level API


### gtk_draw_hl

This module provides a high-level drawing interface which automatically
handles redrawing on exposure, and bundles the most likely events to
be needed.

Note:

This module has undergone a major rewrite which has considerably
streamlined the code. To the ordinary user, the most noticable difference
is that the backing image is now a cairo image surface rather than a
GDK pixbuf. When using PLplot, the "memcairo" device is not readily usable
any more, however cumulative plotting (e.g. PLplot's strip charts) now
works correctly.

### Routine List

* hl_gtk_drawing_area_new; Create the drawing area.
* hl_gtk_drawing_area_get_surface; Get the backing cairo surface
* hl_gtk_drawing_area_expose_cb; Default callback for expose events.
* hl_gtk_drawing_area_destroy_cb; Default callback for destroy signal
* hl_gtk_drawing_area_resize_cb; Default callback for size-allocate signal
* hl_gtk_drawing_area_cairo_new; Create a cairo context attached to the
backing surface.
* hl_gtk_drawing_area_resize: Resize the drawing area and the backing
surface
* hl_gtk_drawing_area_cairo_destroy; Destroy the context.

#### hl_gtk_drawing_area_new


```fortran
  function hl_gtk_drawing_area_new(scroll, size, ssize, expose_event, &
       & data_expose, button_press_event, data_button_press, &
       & button_release_event, data_button_release, scroll_event, &
       & data_scroll, motion_event, data_motion, realize, data_realize, &
       & configure_event, data_configure, key_press_event, data_key_press, &
       & key_release_event, data_key_release, enter_event, data_enter, &
       & leave_event, data_leave, destroy, data_destroy, event_mask, &
       & event_exclude, auto_add_mask, &
       & tooltip, has_alpha, size_allocate, data_size_allocate) result(plota)

    type(c_ptr) :: plota
    type(c_ptr), intent(out), optional :: scroll
    integer(kind=c_int), intent(in), optional, dimension(2) :: size, ssize
    type(c_funptr), optional :: expose_event, button_press_event, &
         & button_release_event, scroll_event, key_press_event, &
         & key_release_event, motion_event, realize, configure_event,&
         & enter_event, leave_event, destroy, size_allocate
    type(c_ptr), intent(in), optional :: data_expose, data_button_press, &
         & data_button_release, data_scroll, data_motion, data_realize, &
         & data_configure, data_key_press, data_key_release, data_enter, &
         & data_leave, data_destroy, data_size_allocate
    integer(kind=c_int), intent(in), optional :: event_mask, event_exclude
    integer(kind=c_int), intent(in), optional :: auto_add_mask
    character(kind=c_char), dimension(*), optional, intent(in) :: tooltip
    integer(kind=c_int), intent(in), optional :: has_alpha

```
 A high-level drawing area


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> SCROLL </td><td>  c_ptr </td><td>  optional </td><td>  If present, then the drawing area will be
 		placed in a scrollable window, whose pointer will be returned
 		here. If it is present, then it rather than the drawable should
 		be used for packing.

</td>
</tr>
<tr><td> SIZE </td><td>  c_int() </td><td>  optional </td><td>  The requested size for the area. If no size is
 		given then a default size of 256x256 is used.

</td>
</tr>
<tr><td> SSIZE </td><td>  c_int() : </td><td>  optional </td><td>  The requested size for a scrolling window

</td>
</tr>
<tr><td> EXPOSE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for expose-event signal
 		N.B. In GTK3 the signal is called "draw". If this is not given
 		then a default handler is provided which copies the image
 		surface to the drawing area.

</td>
</tr>
<tr><td> DATA_EXPOSE </td><td>  c_ptr </td><td>  optional </td><td>  Data for expose_event callback

</td>
</tr>
<tr><td> BUTTON_PRESS_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for button-press-event
 		signal

</td>
</tr>
<tr><td> DATA_BUTTON_PRESS </td><td>  c_ptr </td><td>  optional </td><td>  Data for button_press_event callback

</td>
</tr>
<tr><td> BUTTON_RELEASE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for
 		button-release-event signal

</td>
</tr>
<tr><td> DATA_BUTTON_RELEASE </td><td>  c_ptr </td><td>  optional </td><td>  Data for button_release_event
 		callback

</td>
</tr>
<tr><td> SCROLL_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for scroll-event signal

</td>
</tr>
<tr><td> DATA_SCROLL </td><td>  c_ptr </td><td>  optional </td><td>  Data for scroll_event callback

</td>
</tr>
<tr><td> REALIZE </td><td>  c_funptr </td><td>  optional </td><td>  Callback for realize signal

</td>
</tr>
<tr><td> DATA_REALIZE </td><td>  c_ptr </td><td>  optional </td><td>  Data for realize callback

</td>
</tr>
<tr><td> CONFIGURE_EVENT </td><td> c_funptr </td><td>  optional </td><td>  Callback for configure-event signal

</td>
</tr>
<tr><td> DATA_CONFIGURE </td><td>  c_ptr </td><td>  optional </td><td>  Data for configure_event callback

</td>
</tr>
<tr><td> KEY_PRESS_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for key-press-event
 		signal

</td>
</tr>
<tr><td> DATA_KEY_PRESS </td><td>  c_ptr </td><td>  optional </td><td>  Data for key_press_event callback

</td>
</tr>
<tr><td> KEY_RELEASE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for
 		key-release-event signal

</td>
</tr>
<tr><td> DATA_KEY_RELEASE </td><td>  c_ptr </td><td>  optional </td><td>  Data for key_release_event
 		callback

</td>
</tr>
<tr><td> MOTION_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the motion-notify-event
 		signal

</td>
</tr>
<tr><td> DATA_MOTION </td><td>  c_ptr </td><td>  optional </td><td>  Data for motion_event

</td>
</tr>
<tr><td> ENTER_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the enter-notify-event
 		signal

</td>
</tr>
<tr><td> DATA_ENTER </td><td>  c_ptr </td><td>  optional </td><td>  Data for enter_event

</td>
</tr>
<tr><td> LEAVE_EVENT </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the leave-notify-event
 		signal

</td>
</tr>
<tr><td> DATA_LEAVE </td><td>  c_ptr </td><td>  optional </td><td>  Data for leave_event

</td>
</tr>
<tr><td> DESTROY </td><td>  c_funptr </td><td>  optional </td><td>  Callback when the widget is destroyed.

</td>
</tr>
<tr><td> DATA_DESTROY </td><td>  c_ptr </td><td>  optional </td><td>  Data to pass to the destroy callback.

</td>
</tr>
<tr><td> EVENT_MASK </td><td>  c_int </td><td>  optional </td><td>  Mask for which events to pass.

</td>
</tr>
<tr><td> EVENT_EXCLUDE </td><td>  c_int </td><td>  optional </td><td>  Mask for events not to pass (this might
 		used to prevent auto-enabling an event that should only
 		be enabled by user actions)

</td>
</tr>
<tr><td> AUTO_ADD_MASK </td><td>  boolean </td><td>  optional </td><td>  Set to FALSE to disable automatically
 		adding events to the event mask if a handler is provided.

</td>
</tr>
<tr><td> TOOLTIP </td><td>  string </td><td>  optional </td><td>  Tooltip for the drawing area.

</td>
</tr>
<tr><td> HAS_ALPHA </td><td>  boolean </td><td>  optional </td><td>  If a pixbuf is used, should it have
 		an alpha (transparency) channel (default=FALSE)

</td>
</tr>
<tr><td> SIZE_ALLOCATE </td><td>  c_funptr </td><td>  optional </td><td>  Callback for the
 		'size-allocate' signal

</td>
</tr>
<tr><td> DATA_SIZE_ALLOCATE </td><td>  c_ptr </td><td>  optional </td><td>  Data for size_allocate.
</td>
</tr></table>

 Odd notes on mask interactions and other things.

 * Scroll (wheel) events, are enabled by GDK_SCROLL_MASK or
 GDK_BUTTON_PRESS_MASK, thus (as far as I can see) there is no way
 to mask wheel events while allowing button presses to be processed.
 * It does not appear to be possible to remove events by unsetting bits
 in the event mask.
 * Adding a tooltip looks to implicitly enable some events.
 * An example where an explict EVENT_MASK and EVENT_EXCLUDE might be
 useful would be to enable motion events only if a button is down.
 * If an explicit size is given then the drawing area cannot be made
 smaller than that by resizing the containing window

#### hl_gtk_drawing_area_get_surface


```fortran
  function hl_gtk_drawing_area_get_surface(area) result(isurface)
    type(c_ptr) :: isurface
    type(c_ptr), intent(in) :: area

```
 Convenience routine to get the backing surface of a drawing area.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The drawing area whose surface is required.
</td></tr></table>


#### hl_gtk_drawing_area_expose_cb


```fortran
  function hl_gtk_drawing_area_expose_cb(area, event, data) bind(c) &
       & result(rv)
    integer(kind=c_int) :: rv
    type(c_ptr), value :: area, event, data

```
 Default callback for exposing a drawing area. For this to be connected
 no explicit expose callback should be specified.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The drawing area

</td>
</tr>
<tr><td> EVENT </td><td>  c_ptr </td><td>  required </td><td>  GTK2 = event structure, GTK3 = a cairo context
 		Since this differs between versions, we won't use it.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  required </td><td>  A pointer to user data (not used).
</td></tr></table>


#### hl_gtk_drawing_area_destroy_cb


```fortran
  subroutine hl_gtk_drawing_area_destroy_cb(area, data) bind(c)
    type(c_ptr), value :: area, data

```
 Default callback for the destroy signal on the drawing area.
 Just destroys the backing surface.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The drawing area being destroyed.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  required </td><td>  User data for the callback (not used)
</td></tr></table>


#### hl_gtk_drawing_area_resize_cb


```fortran
  subroutine hl_gtk_drawing_area_resize_cb(area, data) bind(c)
    type(c_ptr), value :: area, data

```
 Default call back for resizing the drawing area, just
 copies the old backing store to the new one


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The drawing area being destroyed.

</td>
</tr>
<tr><td> DATA </td><td>  c_ptr </td><td>  required </td><td>  User data for the callback (not used)
</td></tr></table>


#### hl_gtk_drawing_area_cairo_new


```fortran
  function hl_gtk_drawing_area_cairo_new(area) result(cr)
    type(c_ptr) :: cr
    type(c_ptr), intent(in) :: area

```
 Create a cairo context which will draw into the backing surface


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The drawing area to which we will draw.
 
 After the drawing operations, you should call `gtk_widget_queue_draw`
 to update the plot on the screen and `hl_gtk_pixbuf_cairo_destroy`
 to destroy the cairo context.
</td></tr></table>


#### hl_gtk_drawing_area_cairo_destroy


```fortran
  subroutine hl_gtk_drawing_area_cairo_destroy(cr, destroy_surface)

    type(c_ptr), intent(inout) :: cr
    integer(kind=c_int), intent(in), optional :: destroy_surface

```

<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> </td><td>  </td><td>  </td><td> 

 Update the backing surface and destroy the cairo context
</td>
</tr></table>


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> CR </td><td>  c_ptr </td><td>  required </td><td>  The cairo context to put in the pixbuf

</td>
</tr>
<tr><td> DESTROY_SURFACE </td><td>  boolean  </td><td>  optional </td><td>  Set to TRUE to destroy the
 		cairo_surface as well as the context. Normally the cairo
 		surface is destroyed by the destroy callback of the drawing
 		area, so does not need to be explicitly destroyed.
</td>
</tr></table>

 This is called following drawing operations to the context created by
 `hl_gtk_drawing_area_cairo_new`. N.B. This does not update the window,
 use gtk_widget_queue_draw to do that.

#### hl_gtk_drawing_area_resize


```fortran
  subroutine hl_gtk_drawing_area_resize(area, size, copy)
    type(c_ptr), intent(in) :: area
    integer(kind=c_int), intent(in), optional, dimension(2) :: size
    logical, optional, intent(in) :: copy

```
 Resize a drawing area and its backing store.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> AREA </td><td>  c_ptr </td><td>  required </td><td>  The area to resize.

</td>
</tr>
<tr><td> SIZE </td><td>  int(2)  </td><td>  optional </td><td>  The new size, if omitted, then the
 		backing store is resized to match the drawing area (e.g.
 		after resizing the containing window).
</td></tr></table>


### These routines are obsolete, but are retained for the time being to

let older codes work




























