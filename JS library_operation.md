An operation.

Since [1.0beta3](../releases/tag/1.0beta3).

Child of _[Webos.Observable](JS library_observable)_.

# Methods

* **started**() : Check if this operation is started.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
* **progress**() : Get this operation's progress.
  Returns: _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ 
* **completed**() : Check if this operation is completed.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
* **result**() : Get this operation's result.
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
* **failed**() : Check if this operation is failed.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
* **setStarted**() : Mark this operation as started.
* **setProgress**(value) : Set this operation's progress.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **value** This operation's progress, in percentages.
* **setCompleted**(result, [data]) : Mark this operation as completed.
 * __ **result** This operation's result. False values will mark the operation as failed.
 * __ **[data]** This operation's result data, if not provided as first argument.
* **addCallbacks**(callbacks) : Add callbacks to this operation.
 * _[Webos.Callback](JS library_callback)_ **callbacks** The callbacks,
* **abort**() : Abort this operation.
* **pause**() : Pause this operation.
* **resume**() : Resume this operation.
* **always**(callback) : Execute a callback then this operation is completed (success or error).
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **callback** The callback.
* **done**(callback) : Execute a callback then this operation succeeds.
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **callback** The callback.
* **fail**(callback) : Execute a callback then this operation fails.
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **callback** The callback.
* **then**(doneFilter, failFilter, progressFilter) : Execute a callback then this operation succeeds, fails and progresses.
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **doneFilter** The callback to execute when the operation succeeds.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **failFilter** The callback to execute when the operation fails.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **progressFilter** The callback to execute when the operation progresses.

# Static methods

* _[Webos.Operation](JS library_operation)_ Operation.**create**() : Create a new operation.
* _[Webos.Operation](JS library_operation)_ Operation.**multiple**(length) : Create a multiple operation. The method `setCompleted()` must be called several times.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **length** The number of sub-operations.
* _[Webos.Operation](JS library_operation)_ Operation.**createCompleted**() : Create a new completed operation.
* _[Webos.Operation.Group](JS library_operation.group)_ Operation.**group**(observables) : Put operations in a group.
 * _[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)|[Webos.Operation](JS library_operation)_ **observables** Operation(s).
