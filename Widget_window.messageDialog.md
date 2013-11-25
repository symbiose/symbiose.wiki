This function returns a **[window](Widget_window)** which is a message dialog.

Description
===

> _jQuery_ $.w.<strong>window.messageDialog</strong>( _object_ <strong>data</strong> )

Creates an message dialog.

Parameters
===

* _object_ **data** : the message window's data.
 * _string_ **type** : the message dialog type. Can be _information_, _error_ or _warning_.
 * _string_ **title** : the window's title
 * _string_ **label** : the dialog's message
 * _string_ **details** : some details displayed after the message
 * _string_ **closeLabel** : the close button value
 * _jQuery_ **parentWindow** = [$.w.window.getActive()](Widget_window#static-methods) : the parent window.

Return value
===

A _jQuery_ object corresponding to the created window.

Options, methods, events, examples
===

See [window](Widget_window).