An observable object.

Since [1.0alpha1](../releases/tag/1.0alpha1).

# Methods

* **on**(**event**, **[fn]**) : Listen to an event.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **event** The event's name. Multiple events can be listened if a space-separated list of events is provided. Namespaces are supported too. If it's an object, it must associate events to callbacks.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **[fn]** The callback which will be called when the event will be triggered.
* **bind**() : @deprecated Use Observable#on() instead.
* **once**(**event**, **fn**) : Listen once to an event.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **event** The event's name.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **fn** The callback which will be called when the event will be triggered.
* **one**() : @deprecated Use Observable#once() instead.
* **off**(**key**, **[fn]**) : Stop listening to an event.
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)|[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **key** The callback's ID or the event's name.
 * _[Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)_ **[fn]** The callback.
* **unbind**() : @deprecated Use Observable#off() instead.
* **trigger**(**event**, **[data]**, **[thisObj]**) : Trigger an event.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **event** The event's name.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **[data]** Data to provide to callbacks.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **[thisObj]** Scope in which callbacks will be executed.
* **notify**() : @deprecated Use Observable#trigger() instead.

# Static methods

* Webos.Observable.**build**(**object**) : Build an observable from an existing object.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **object** The original object.
* Webos.Observable.**group**(**observables**) : Put observables in a group.
 * _[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)|[Webos.Observable](JS library_observable)_ **observables** Observable(s).
