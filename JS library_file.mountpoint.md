A mount point.

Since [1.0beta1](../releases/tag/1.0beta1).

Child of _[Webos.Model](JS library_model)_.

# Methods

* **local**() : Get the local path.
  Returns: _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ 
* **setData**(data) : Set this mount point's data.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The mount point's data.
* **data**() : Get this mount point's data.
  Returns: _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ 
* **getRelativePath**(path) : Build a path relative to this mount point's local path from an absolute path.
  Returns: _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** The absolute path.
* **getWebosPath**(path) : Build an absolute path from a path relative to this mount point's local path.
  Returns: _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** The path, relative to this mount point's local path.

# Static methods

_This class hasn't any static method._
