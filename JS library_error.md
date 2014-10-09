An error.

Since [1.0 alpha 1](../releases/tag/1.0 alpha 1).

# Methods

_This class hasn't any method._

# Static methods

* Webos.Error.**callback**() : The callback triggered when an error occurs.
* Webos.Error.**logError**(error) : Log an error.
 * _[Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)|[Webos.Error](JS library_error)_ **error** The error.
* Webos.Error.**catchError**(error) : Catch an error.
This method logs the error and triggers the error callback.
 * _[Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)|[Webos.Error](JS library_error)_ **error** The error.
* _[Webos.Error](JS library_error)_ Webos.Error.**build**(message, [details]) : Build an error.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **message** The error message.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[details]** The error details.
* Webos.Error.**trigger**(message, [details]) : Build and trigger an error.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **message** The error message.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[details]** The error details.
* Webos.Error.**log**(message, [details]) : Build and log an error.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **message** The error message.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[details]** The error details.
* _[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)_ Webos.Error.**getStackTrace**() : Get the current stack trace.
* Webos.Error.**setErrorHandler**(The) : Set the error callback.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **The** callback.
