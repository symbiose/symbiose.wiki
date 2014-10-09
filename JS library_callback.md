Creates an instance of Webos.Callback, containing a callback function which will be called in case of success and onther one which will be called if an error happens.

Since [1.0 alpha 1](../releases/tag/1.0 alpha 1).

# Methods

_This class hasn't any method._

# Static methods

* _[Webos.Callback](JS library_callback)_ Webos.Callback.**toCallback**(The, Callback) : Convert a variable to a Webos.Callback object.
 * _arg_ **The** value which will be converted.
 * _[replacement]_ **Callback** functions if some of the first argument are missing. If it is not a Webos.Callback object, it will be converted.
* _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ undefined.**isSuccess**() : Check if the result is a success.
* _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ undefined.**getData**() : Get this result's data.
* _[Webos.Error](JS library_error)_ undefined.**getError**([msg]) : Get the error, if there is one.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[msg]** An error message can be provided.
* undefined.**triggerError**() : Trigger the error if the result is not a success.
* undefined.**logError**([msg]) : Log the error, if there is one.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[msg]** An error message can be provided.
