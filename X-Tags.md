[X-Tags](http://x-tags.org) enables the developer to separate the interface and the application logic.

# Create a user interface

To create a new interface, just create a file named **/usr/share/templates/<em>yourApp</em>/main.html**.

Vous pourrez alors utiliser tous les éléments HTML, mais aussi les widgets de Symbiose.
You can use all HTML elements, but also [Symbiose's widgets](Widget).

```html
<x-window width="300"> <!-- A Window -->
   <h1>My super window!</h1> <!-- Window's title -->
   <p>Hello World!</p>
</x-window>
```

## How to use widgets

To insert a widget, you'll have to create a tag which has the name: _x-_ plus the widget's name. For example, to insert the widget _switchButton_, you will put the tag `<x-switchButton></x-switchButton>`.

You can specify the widget's options as attributes:
```html
<x-window width="300" title="My super window!" resizable maximizable="0"></x-window>
```
This will create a new window with a width of 300px and the title _My super window!_, resizable but not maximizable.

## Full example

A good example of X-Tags use in the webos is the app _The Widget Factory_. Have a look on the [file `/usr/share/templates/twf/main.html`](https://github.com/symbiose/symbiose/blob/master/usr/share/templates/twf/main.html)!

# Displaying the interface

To show the interface, a javascript file must be created in order to:
* load the interface file (the HTML file created previously),
* open your app's window.

```
W.xtag.loadUI('/path/to/the/html/file', function(myWindow) { //Load the HTML file
	$(myWindow).window('open'); //Open the window
});
```