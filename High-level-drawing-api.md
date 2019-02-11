## Gtk-fortran High Level Graphics API

The graphics specific modules provide a high level interface to the
GtkDrawingArea widget which is compatible with the `plplot` library and
at least in simple cases relieves the user of the hassle of managing
redraws. There is also a high level interface to the gdk-pixbuf library
that allows the easy mapping of 2 and 3 dimensional Fortran arrays to
GdkPixbuf objects.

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
 		be used to prevent auto-enabling an event that should only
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
 Update the backing surface and destroy the cairo context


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


### GDK_PIXBUF_HL

Some routines to facilitate the use of GDK pixbufs from Fortran.
Allows the use of short-int images to avoid the issues that may result
from Fortran's 8-bit integers being signed while GdkPixbuf pixels are
unsigned.

#### hl_gdk_pixbuf_new_empty


```fortran
  function hl_gdk_pixbuf_new_empty(width, height, alpha, bits) &
       & result(pixbuf)
    type(c_ptr) :: pixbuf
    integer(kind=c_int), intent(in) :: width, height
    integer(kind=c_int), intent(in), optional :: alpha, bits

```
 Create a new empty pixbuf of the given size


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> WIDTH </td><td>  int </td><td>  required </td><td>  The width in pixels of the pixbuf

</td>
</tr>
<tr><td> HEIGHT </td><td>  int </td><td>  required </td><td>  The height in pixels of the pixbuf

</td>
</tr>
<tr><td> ALPHA </td><td>  boolean </td><td>  optional </td><td>  Whether to include an alpha channel
 		(default=FALSE)

</td>
</tr>
<tr><td> BITS </td><td>  int </td><td>  optional </td><td>  The nuber of bits per sample (default=8).
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_new_file


```fortran
  function hl_gdk_pixbuf_new_file(file, width, height, aspect, &
       & error) result(pixbuf)
    type(c_ptr) :: pixbuf
    character(len=*), intent(in) :: file
    integer(kind=c_int), optional, intent(in) :: width, height, aspect
    character(len=*), optional, intent(out) :: error

```
 Read an image file into a new pixbuf


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> FILE </td><td>  string </td><td>  required </td><td>  The file to read

</td>
</tr>
<tr><td> WIDTH </td><td>  int </td><td>  optional </td><td>  The desired width for the pixbuf

</td>
</tr>
<tr><td> HEIGHT </td><td>  int </td><td>  optional </td><td>  The desired height for the pixbuf

</td>
</tr>
<tr><td> ASPECT </td><td>  boolean </td><td>  optional </td><td>  If sizing is given then set to TRUE
 		to preserve the aspect ratio, or FALSE not to. If both
 		dimensions are given, then the default is FALSE, if one is
 		given, the default is TRUE.

</td>
</tr>
<tr><td> ERROR </td><td>  gerror </td><td>  optional </td><td>  The error code & message.
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_new_data8


```fortran
  function hl_gdk_pixbuf_new_data8(data) result(pixbuf)
    type(c_ptr) :: pixbuf
    integer(kind=c_int8_t), dimension(:,:,:), intent(in) :: data

```
 Create a pixbuf from an RGB(A) array of values.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DATA </td><td>  int8 </td><td>  required </td><td>  The data values as a 1..4 x n x m array.
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_new_data8g


```fortran
  function hl_gdk_pixbuf_new_data8g(data) result(pixbuf)
    type(c_ptr) :: pixbuf
    integer(kind=c_int8_t), dimension(:,:), intent(in) :: data

```
 Create a pixbuf from a greyscale array of values.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DATA </td><td>  int8 </td><td>  required </td><td>  The data values as a n x m array.
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_new_data16


```fortran
  function hl_gdk_pixbuf_new_data16(data) result(pixbuf)
    type(c_ptr) :: pixbuf
    integer(kind=c_short), dimension(:,:,:), intent(in) :: data

```
 Create a pixbuf from an RGB(A) array of values. This version
 uses 2-byte integers to avoid the signing issues of the c_int8_t type.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DATA </td><td>  short </td><td>  required </td><td>  The data values as a 1..4 x n x m array.
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_new_data16g


```fortran
  function hl_gdk_pixbuf_new_data16g(data) result(pixbuf)
    type(c_ptr) :: pixbuf
    integer(kind=c_short), dimension(:,:), intent(in) :: data

```
 Create a pixbuf from a greyscale array of values. This version
 uses 2-byte integers to avoid the signing issues of the c_int8_t type.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> DATA </td><td>  short </td><td>  required </td><td>  The data values as a n x m array.
</td>
</tr></table>

 This routine will usually be called via the generic interface
 hl_gdk_pixbuf_new.

#### hl_gdk_pixbuf_get_pixels8


```fortran
  subroutine hl_gdk_pixbuf_get_pixels8(pixbuf, pixels)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_int8_t), dimension(:,:,:), allocatable, intent(out) :: pixels

```
 Get the pixels of a pixbuf and return them as a Fortran 3xnxm or 4xnxm
 array


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to read

</td>
</tr>
<tr><td> PIXELS </td><td>  int8 </td><td>  required </td><td>  Will contain the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_get_pixels
 interface. Implemented as a subroutine to allow this.

#### hl_gdk_pixbuf_get_pixels16


```fortran
  subroutine hl_gdk_pixbuf_get_pixels16(pixbuf, pixels)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_short), dimension(:,:,:), allocatable, intent(out) :: pixels

```
 Get the pixels of a pixbuf and return them as a Fortran 3xnxm or 4xnxm
 array. This version returns as a short array to evade the signing issues
 of 8-bit integers in Fortran


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to read

</td>
</tr>
<tr><td> PIXELS </td><td>  short </td><td>  required </td><td>  Will contain the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_get_pixels
 interface. Implemented as a subroutine to allow this.

#### hl_gdk_pixbuf_set_pixels8


```fortran
  subroutine hl_gdk_pixbuf_set_pixels8(pixbuf, pixels, xoff, yoff)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_int8_t), dimension(:,:,:), intent(in) :: pixels
    integer, intent(in), optional :: xoff, yoff

```
 Set the pixels of a pixbuf from a Fortran array.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to update

</td>
</tr>
<tr><td> PIXELS </td><td>  int8 </td><td>  required </td><td>  Contains the image to insert.

</td>
</tr>
<tr><td> XOFF </td><td>  int </td><td>  optional </td><td>  The X-offset at which to write the image.

</td>
</tr>
<tr><td> YOFF </td><td>  int </td><td>  optional </td><td>  The Y-offset at which to write the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_set_pixels
 interface.
 N.B. To leave a gap at the "high" sides of the pixbuf, just use a
 smaller input array or array slice than the pixbuf size.

#### hl_gdk_pixbuf_set_pixels8g


```fortran
  subroutine hl_gdk_pixbuf_set_pixels8g(pixbuf, pixels, xoff, yoff)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_int8_t), dimension(:,:), intent(in) :: pixels
    integer, intent(in), optional :: xoff, yoff

```
 Set the pixels of a pixbuf from a Fortran array (greyscale).


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to update

</td>
</tr>
<tr><td> PIXELS </td><td>  int8 </td><td>  required </td><td>  Contains the image to insert.

</td>
</tr>
<tr><td> XOFF </td><td>  int </td><td>  optional </td><td>  The X-offset at which to write the image.

</td>
</tr>
<tr><td> YOFF </td><td>  int </td><td>  optional </td><td>  The Y-offset at which to write the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_set_pixels
 interface.
 N.B. To leave a gap at the "high" sides of the pixbuf, just use a
 smaller input array or array slice than the pixbuf size.

#### hl_gdk_pixbuf_set_pixels16


```fortran
  subroutine hl_gdk_pixbuf_set_pixels16(pixbuf, pixels, xoff, yoff)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_short), dimension(:,:,:), intent(in) :: pixels
    integer, intent(in), optional :: xoff, yoff

```
 Set the pixels of a pixbuf from a Fortran array (16-bit).


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to update

</td>
</tr>
<tr><td> PIXELS </td><td>  short </td><td>  required </td><td>  Contains the image to insert.

</td>
</tr>
<tr><td> XOFF </td><td>  int </td><td>  optional </td><td>  The X-offset at which to write the image.

</td>
</tr>
<tr><td> YOFF </td><td>  int </td><td>  optional </td><td>  The Y-offset at which to write the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_set_pixels
 interface. 
 N.B. To leave a gap at the "high" sides of the pixbuf, just use a
 smaller input array or array slice than the pixbuf size.

#### hl_gdk_pixbuf_set_pixels16g


```fortran
  subroutine hl_gdk_pixbuf_set_pixels16g(pixbuf, pixels, xoff, yoff)
    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_short), dimension(:,:), intent(in) :: pixels
    integer, intent(in), optional :: xoff, yoff

```
 Set the pixels of a pixbuf from a Fortran array (16-bit, greyscale).


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to update

</td>
</tr>
<tr><td> PIXELS </td><td>  short </td><td>  required </td><td>  Contains the image to insert.

</td>
</tr>
<tr><td> XOFF </td><td>  int </td><td>  optional </td><td>  The X-offset at which to write the image.

</td>
</tr>
<tr><td> YOFF </td><td>  int </td><td>  optional </td><td>  The Y-offset at which to write the image.
</td>
</tr></table>

 This is normally called via the generic hl_gdk_pixbuf_set_pixels
 interface. 
 N.B. To leave a gap at the "high" sides of the pixbuf, just use a
 smaller input array or array slice than the pixbuf size.

#### hl_gdk_pixbuf_info


```fortran
  subroutine hl_gdk_pixbuf_info(pixbuf, nchannels, bits, alpha, &
       & height, width, rowstride)

    type(c_ptr), intent(in) :: pixbuf
    integer(kind=c_int), optional, intent(out) :: nchannels, bits, alpha, &
         & height, width, rowstride

```
 Return information about an existing pixbuf.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> PIXBUF </td><td>  c_ptr </td><td>  required </td><td>  The pixbuf to be queried.

</td>
</tr>
<tr><td> NCHANNELS </td><td>  int </td><td>  optional </td><td>  How many channels does the pixbuf have?

</td>
</tr>
<tr><td> BITS </td><td>  int </td><td>  optional </td><td>  How many bits per pixel?

</td>
</tr>
<tr><td> ALPHA </td><td>  boolean </td><td>  optional </td><td>  Does the pixbuf have an alpha channel?

</td>
</tr>
<tr><td> HEIGHT </td><td>  int </td><td>  optional </td><td>  How many rows in the image.

</td>
</tr>
<tr><td> WIDTH </td><td>  int </td><td>  optional </td><td>  How many columns in the image.

</td>
</tr>
<tr><td> ROWSTRIDE </td><td>  int </td><td>  optional </td><td>  How many bytes between the start of
 		successive rows.
</td></tr></table>

</td></tr></table>


#### hl_gdk_pixbuf_get_formats


```fortran
  subroutine hl_gdk_pixbuf_get_formats(names, writable, description, &
       & scalable, license)

    character(len=*), intent(out), dimension(:), allocatable :: names
    logical, intent(out), dimension(:), allocatable, optional :: writable, &
         & scalable
    character(len=*), intent(out), dimension(:), allocatable, &
         & optional :: license
    character(len=*), intent(out), dimension(:), allocatable, &
         & optional :: description

```
 Get information about the available file formats for reading/writing
 pixbufs.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> NAMES </td><td>  f_string() </td><td>  required </td><td>  The names found

</td>
</tr>
<tr><td> WRITABLE </td><td>  logical() </td><td>  optional </td><td>  Whether the formats are writable.

</td>
</tr>
<tr><td> DESCRIPTION </td><td>  f_string() </td><td>  optional </td><td>  Descriptions of the formats.

</td>
</tr>
<tr><td> SCALABLE </td><td>  logical() </td><td>  optional </td><td>  Whether the formats are scalable.

</td>
</tr>
<tr><td> LICENSE </td><td>  f_string() </td><td>  optional </td><td>  The licence of the format module.
</td></tr></table>


#### hl_gdk_pixbuf_format_info


```fortran
  function hl_gdk_pixbuf_format_info(name, mime_types, extensions, &
       & writable, scalable, description, license) result(found)

    logical :: found
    character(len=*), intent(in) :: name
    character(len=*), intent(out), optional, allocatable, &
         & dimension(:) :: mime_types, extensions
    logical, intent(out), optional :: writable, scalable
    character(len=*), intent(out), optional :: description, license

```
 Get information about a specific file type.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> NAME </td><td>  string </td><td>  required </td><td>  The file type to query.

</td>
</tr>
<tr><td> MIME_TYPE </td><td>  fstring() </td><td>  optional </td><td>  Will contain a list of mime-types
		associated with this file type.

</td>
</tr>
<tr><td> EXTENSIONS </td><td>  fstring() </td><td>  optional </td><td>  Will contain a list of file
		extensions normally used for this type.

</td>
</tr>
<tr><td> WRITABLE </td><td>  logical </td><td>  optional </td><td>  Whether the type is writable.

</td>
</tr>
<tr><td> SCALABLE </td><td>  logical </td><td>  optional </td><td>  Whether the type is scalable.

</td>
</tr>
<tr><td> DESCRIPTION </td><td>  f_string </td><td>  optional </td><td>  A description of the file type.

</td>
</tr>
<tr><td> LICENSE </td><td>  f_string </td><td>  optional </td><td>  The license of the module for the
		file type.
</td>
</tr></table>

 Returns .true. if the type is found, .false. if it is not.

#### hl_gdk_pixbuf_format_find


```fortran
  function hl_gdk_pixbuf_format_find(mime_type, extension) result(name)
    character(len=hl_gdk_pixbuf_type_len) :: name
    character(len=*), intent(in), optional :: mime_type, extension

```
 Find the format type appropriate to a mime_type or a
 filename extension.


<table>
<tr><th>Argument </th><th> Type </th><th> Required? </th><th> Description

</th>
</tr>
<tr><td> MIME_TYPE </td><td>  f_string </td><td>  optional </td><td>  The mime-type to match.

</td>
</tr>
<tr><td> EXTENSION </td><td>  f_string </td><td>  optional </td><td>  The file extension to match.
</td>
</tr></table>

 If no match is found then an empty string is returned.
 Mime_type has precedence over extension.
