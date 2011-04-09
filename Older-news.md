* 03-17-2011: all branches merged with the "master" branch.
* 03-15-2011: a temporary test branch has been created, where logical(c_bool) have been replaced by integer(c_int) in all the project, GTK+ using an int for the gboolean type. This branch will be merged with the devel branch when enough tested.
* 03-13-2011: bug correction in cfwrapper.py and gtk-auto.f90 => functions returning a gpointer now return a c_ptr instead of a c_funptr. 
* 03-13-2011: updated menu.f90, bazaar.f90 and gtkhello2.f90. Only the events callback functions must have an "event" argument. In gtkhello2.f90, there is an example of passing data to a callback function (jtappin contribution).
* 02-26-2011: A new example menu.f90 has been added. Enumerations are now automatically generated.
* 02-22-2011: array arguments are now implemented. Add a script to compile and run all examples.
* 02-21-2011: add links toward examples in the Screenshots page.
* 02-20-2011: add a list of tested widgets.
* 02-19-2011: add a bazaar.f90 example with many widgets.

Back to [[Home]]