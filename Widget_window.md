The widget **window** represents a window.

Description
===

> _jQuery_ $.w.<strong>window</strong>( _object_ <strong>options</strong> )

Creates a window.

Parameters
===

* _object_ **options** : window's options.

Return value
===

A _jQuery_ object corresponding to the created window.

Options
===

* _string_ **title** : the window's title
* _string|[Webos.Icon](Library_icon)_ **icon** : the window's icon
* _number_ **width** : the window's width
* _number_ **height** : teh window's height
* _boolean_ **closeable** : true if the window cannot be closed by the user
* _boolean_ **maximizable** : true if the window cannot be maximizedby the user
* _boolean_ **hideable** : true if the window cannot be hidden by the user
* _boolean_ **maximized** : true if the window is maximized when opened
* _jQuery_ **parentWindow** : the parent window
* **workspace** : the window's workspace
* _string_ **stylesheet** : the window's stylesheet

Methods
===

* **open**() : open the window
* **close**() : close the window
* **maximize**() : maximize the window
* **minimize**() : minimize the window
* **minimizeOrMaximize**() : maximize/minimize the window, depending on its current status
* **hide**() : hide the window
* **show**() : show the window
* **hideOrShow**() : hide/show the window, depending on its current status
* **toForeground**() : send the window to foreground
* **toBackground**() : send the window to background
* **hideOrShowOrToForeground**() : hide/show/send to foreground the window, depending on its current status
* _array_ **states**() : get current window's statuses
* **is**( _string_ **state** ) : check if the window is in a given status
* _object_ **dimentions**() : get the window's dimentions
* _object_ **contentDimentions**() : get the window's content dimentions
* _object_ **position**() : get the window's position
* _jQuery_ **header**() : get the window's headers
* **center**() : move the window in the center of the screen
* **loading**( _boolean_ **value** [, _object_ **options** ] ) : define if the window is loading or not. 

Events
===

* **beforeopen** : before the window is opened
* **open** : when the window is opened
* **afteropen** : after the window is opened
* **beforeclose** : before the window is closed
* **close** : when the window is closed
* **afterclose** : after the window is closed
* **maximize** : when the window is maximized
* **resize** : when the window is resized
* **minimize** : when the window is maximized
* **hide** : when the window is hidden
* **show** : when the window is shown
* **toforeground** : when the window is sent to foreground
* **tobackground** : when the window is sent to background
* **loadingstart** : when the window is loading
* **loadingstop** : when the window is loaded
* **stylesheetload** : when the window's stylesheet is loaded
* **changetitle** : when the window's title is changed

Static methods
===

* $.webos.window.**hideAll**() : hide all windows
* $.webos.window.**showAll**() : show all windows
* $.webos.window.**hideOrShowAll**() : hide/show all windows
* _jQuery_ $.webos.window.**getActive**() : get the currently active window
* $.webos.window.**allToBackground**() : send all windows to background
* $.webos.window.**allToBackGroundExcluding**( _jQuery_ **excludedWindow** ) : send all windows to background, excluding the specified window
* _jQuery_ $.webos.window.**getWindows**() : get all windows
* _jQuery_ $.webos.window.**getWindowById**( _number_ **id** ) : get the window with the specified id

Examples
===

Open a basic window
---

```js
var myWindow = $.w.window({
   title: 'Test' //The window's title
});

//Window's content
var windowContent = myWindow.window('content');
windowContent.html('Hello World !');

myWindow.window('open'); //Now open the window
```

See also...
===

* [window.main](Widget_window.main) - A main app's window
* [window.about](Widget_window.about) - An "About" window
* [window.dialog](Widget_window.dialog) - A dialog
* [window.confirm](Widget_window.confirm) - A confirm dialog
* [window.messageDialog](Widget_window.messageDialog) - An information dialog