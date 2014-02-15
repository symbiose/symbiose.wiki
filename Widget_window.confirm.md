This function returns a **[window](Widget_window)** which is a confirm dialog.

Description
===

> _jQuery_ $.w.<strong>window.confirm</strong>( _object_ <strong>data</strong> )

Creates an confirm dialog.

Parameters
===

* _object_ **data** : the confirm window's data.
 * _string_ **title** : the window's title
 * _string_ **label** : the dialog's message
 * _string_ **details** : some details displayed after the message
 * _function_ **cancel** : a callback executed if the user cancels
 * _function_ **confirm** : a callback executed if the user confirms
 * _string_ **cancelLabel** : the cancel button value
 * _string_ **confirmLabel** : the confirm button value
 * _jQuery_ **parentWindow** = [$.w.window.getActive()](Widget_window#static-methods) : the parent window.

Return value
===

A _jQuery_ object corresponding to the created window.

Options, methods, events, examples
===

See [window](Widget_window).