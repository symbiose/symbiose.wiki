A user interface (i.e. a desktop environment).

Since [1.0alpha1](../releases/tag/1.0alpha1).

Child of _[Webos.Model](JS library_model)_.

# Methods

_This class hasn't any method._

# Static methods

* _[Webos.UserInterface](JS library_userinterface)_ Webos.UserInterface.**get**(name, data) : Get a user interface, given its data and name.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **name** The UI's name.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The UI's data.
* _[Webos.UserInterface](JS library_userinterface)_ Webos.UserInterface.**current**() : Get the current user interface.
* Webos.UserInterface.**load**(name, callback) : Load an UI.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **name** The UI's name.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.UserInterface.**getList**(callback) : Get a list of all enabled user interfaces.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.UserInterface.**getInstalled**(callback) : Get a list of all installed UIs.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.UserInterface.**showLoadingScreen**() : Show the loading screen.
* Webos.UserInterface.**setLoadingScreenText**(msg) : Set the loading screen's text.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **msg** The text.
* Webos.UserInterface.**hideLoadingScreen**() : Hide the loading screen.
* Webos.UserInterface.**writeConsole**(msg) : Write a message in the console.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **msg** The message.
* Webos.UserInterface.**clearConsole**() : Clear the console.
* Webos.UserInterface.**showConsole**() : Show the console.
* Webos.UserInterface.**hideConsole**() : Hide the console.
* Webos.UserInterface.**toggleConsole**() : Toggle the console.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ undefined.**id**() : Get this booter's ID.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ undefined.**name**() : Get the UI's name.
* _jQuery_ undefined.**element**() : Get the element containing the whole UI.
* undefined.**load**(callback) : Load the UI.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* undefined.**disableAutoLoad**() : Disable autoload.
The function `finishLoading()` should be called.
  Deprecated: Use `async()` instead..
* _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ undefined.**async**() : Make this booter asynchronous.
* _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ undefined.**loaded**() : Check if this UI is loaded.
* undefined.**unload**() : Unload this UI.
