A server call.

Since [1.0alpha1](../releases/tag/1.0alpha1).

Child of _[Webos.Operation](JS library_operation)_.

# Methods

_This class hasn't any method._

# Static methods

* _[Webos.ServerCall[]](JS library_servercall[])_ Webos.ServerCall.**getList**([status]) : Get a list of all server calls.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **[status]** Filter calls with a specific status.
* _[Webos.ServerCall[]](JS library_servercall[])_ Webos.ServerCall.**getPendingCalls**() : Get a list of pending calls.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ Webos.ServerCall.**getCompletedCalls**() : Get the number of completed calls.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ Webos.ServerCall.**getNbrPendingCalls**() : Get the number of pending calls.
* _[Webos.ServerCall.Group](JS library_servercall.group)_ Webos.ServerCall.**join**() : Join some server calls in a group.
Server calls must be passed as arguments.
* undefined.**add**(request, callback) : Add a server call to the group.
 * _[Webos.ServerCall](JS library_servercall)_ **request** The server call.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* undefined.**load**(callback) : Load all server calls in the group.
 * _[Webos.Callback[]](JS library_callback[])|[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ undefined.**getChannel**(channel) : Get a channel's content.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **channel** The channel number.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ undefined.**getStandardChannel**() : Get the standard channel's content.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ undefined.**getErrorsChannel**() : Get the errors' channel's content.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ undefined.**getAllChannels**() : Get all channel's content.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ undefined.**getStatusCode**() : Get this status code.
* _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ undefined.**getStatusClass**() : Get this status class.
* _[Webos.Error](JS library_error)_ undefined.**getError**([msg]) : Get the response's error, if there is one.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **[msg]** An error message can be provided.
