# Options

The widget's options.

# Methods

* _Number_ **id**() : Get this widget's id.
* _Number_ **pid**() : Get the process id which was running when creating the widget.
* **destroy**() : Destroy this widget.
* _String_ **selector**() : Get a selector for this widget.

# Static methods

* _String_ $.webos.widget.**namespace**() : Get the widgets' namespace.
* _String_ $.webos.widget.**_widgetSelector**(**widgetName**) : Get a widget selector.
 * _String_ **widgetName** The widget's name.
* _Boolean_ $.webos.widget.**is**(**element**, **widgetName**) : Check if an element if a specified widget or not.
 * _jQuery_ **element** The element which will be tested.
 * _String_ **widgetName** The widget's name.
* _jQuery_ $.webos.widget.**filter**(**element**, **widgetName**) : Filter elements by widget name.
 * _jQuery_ **element** Elements to filter.
 * _String_ **widgetName** The widget's name.
* _String_ $.webos.widget.**get**(**element**) : Get an element's widget name.
  **Deprecated**: Manipulates a large number of elements..
 * _jQuery_ **element** The element.
* _jQuery_ $.webos.widget.**listAll**() : List all widgets.
  **Deprecated**: Manipulates a large number of elements..
* $.webos.widget.**list**() : List all widgets.
  **Deprecated**: Use $.webos.widget.listAll() instead..
