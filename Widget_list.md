A list.

Child of [$.webos.container](Widget_container).

# Options

Options:
 - _Array_ `columns`: the list's columns
 - _Array_ `buttons`: the list's buttons
 - _Boolean_ `multipleSelection=true`: true to enable multiple selection

# Methods

* _jQuery_ **addColumn**(**[value]**) : Add a new column.
 * _String_ **[value]** The new column's content.
* _jQuery_ **column**(**id**, **[content]**) : Get/set a column.
 * _Number_ **id** The column id.
 * _String_ **[content]** The column's content.
* **sort**(**column**, **invert**) : Sort this list by column.
 * _Number_ **column** The column id.
 * _Boolean_ **invert** True to invert sorting.
* **addButton**(**button**) : Add a new button to this list.
 * _jQuery_ **button** The button.
* _jQuery_ **items**() : Get this list's items.
* _jQuery_ **selection**(**selection**) : Get/set this current list's selection.
 * _String|Number_ **selection** The selection range. Can be `4` or `0-9`.

# Static methods

_This class hasn't any static method._
