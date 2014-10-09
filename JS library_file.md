`Webos.File` represents a file.

Listing files in the user's home folder :
```js
W.File.listDir('~', [function(files) { //We want to list files in the home folder (which is "~")
   var list = 'Files : ';
   for (var i = 0; i < files.length; i++) { //For each file
      var file = files[i];
      list += ' '+file.get('basename'); //Add the file to the list
   }
   alert(list); //Show the list
}, function(response) { //An error occured
   response.triggerError('Cannot list files in folder');
}]);
```


Since [1.0alpha1](../releases/tag/1.0alpha1).

Child of _[Webos.Model](JS library_model)_.

# Methods

* **hydrate**(data) : Update file's data, and complete automatically missing data.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The new data.
* **mountPoint**() : Get this file's mount point.
  Returns: _[Webos.File.MountPoint](JS library_file.mountpoint)_ 
* **matchesMimeType**(mimeType) : Check if a file matches a MIME type. Jockers `*` are supported.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **mimeType** The MIME type to check.
* **load**(callback) : Load this file's data.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **rename**(newName, callback) : Rename this file.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **newName** The new name for the file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **remove**(callback) : Delete this file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **readAsText**(callback) : Read this file's content as text.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **readAsBinary**(callback) : Read this file's content as base64-encoded string.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **readAsBlob**(callback) : Read this file's content as a blob.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **readAsDataUrl**(callback) : Read this file's content as a data URL.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **contents**(callback) : Get this file/directory's content.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback. If this file is a directory, an array of files will be provided.
* **getContents**() : Get this file/directory's content.
  Deprecated: Since 1.0 alpha 3, you are supposed to use Webos.File#contents()..
* **writeAsText**(contents, callback) : Write this file's content as text.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **contents** The new content for this file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **writeAsBinary**(contents, callback) : Write this file's content as base 64 data.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **contents** The new content for this file, base64-encoded.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **writeAsDataUrl**(dataUrl, callback) : Write this file's content as data URL.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **dataUrl** The data URL.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **writeAsBlob**(blob, callback) : Write this file's content as a Blob.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _Blob_ **blob** The blob.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **setContents**(contents, callback) : Write this file's content as text.
  Deprecated: Since 1.0 beta 1, use Webos.File#writeAsText()..
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **contents** The new content for this file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **share**(callback) : Share this file and get the public URL.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **sync**(callback) : Sync changed attributes with the server.
  Returns: _[Webos.Operation](JS library_operation)_ 
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* **can**(auth) : Check if the user can execute a given action on this file.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **auth** The name of the authorization. Can be "read" or "write".
* **is**(label) : Check if this file has a given label.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **label** The label.
* **checkAuthorization**(auth, callback) : Check if the user can execute a given action on this file. Trigger an error if not.
  Returns: _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ 
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **auth** The name of the authorization. Can be "read" or "write".
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.

# Static methods

* _[Webos.File](JS library_file)_ Webos.File.**get**(file, [data], [disableCache]) : Get a file.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **file** The path to the file.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **[data]** The file's data.
 * _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ **[disableCache]** If set to true, the file will not be stored in the cache.
* Webos.File.**load**(path, callback) : Load a file's metadata.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **path** The path to the file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**listDir**(path, callback) : List a directory's files.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **path** The path to the directory.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**createFile**(path, callback) : Create an empty file.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **path** The path to the new file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**createFolder**(path, callback) : Create a new folder.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **path** The path to the new folder.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**copy**(source, dest, callback) : Copy a file.
 * _[Webos.File](JS library_file)|[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **source** The source file.
 * _[Webos.File](JS library_file)|[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **dest** The destination file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**move**(source, dest, callback) : Move a file.
 * _[Webos.File](JS library_file)|[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **source** The source file.
 * _[Webos.File](JS library_file)|[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **dest** The destination file.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* Webos.File.**SearchResultItem**(data, file) : A search result item.
 * _object_ **data** The result data.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **file** The file.
* _[Webos.Operation](JS library_operation)_ Webos.File.**search**(options, callback) : Search files.
 * _object_ **options** Search's options.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ Webos.File.**isCached**(path) : Check if a file is in the cache.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **path** The path to the file.
* Webos.File.**clearCache**([path], [clearParentCache]) : Clear the cache.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)|[Webos.File](JS library_file)_ **[path]** If specified, only the corresponding file's cache will be cleared.
 * _[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)_ **[clearParentCache]** If set to true, the parent's cache will also be cleared.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ Webos.File.**beautifyPath**(path) : Beautify a path.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** The path to beautify.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ Webos.File.**cleanPath**(path) : Clean a path.
  Deprecated: Use Webos.File.beautifyPath() instead..
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **path** The path to clean.
* _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ Webos.File.**bytesToSize**(bytes) : Convert a size in bytes to a human-readable file size (e.g. 1024 -> 1 Kio).
 * _[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)_ **bytes** The size to convert.
* Webos.File.**mount**(point, callback) : Mount a device.
 * _[Webos.File.MountPoint](JS library_file.mountpoint)_ **point** The mount point.
 * _[Webos.Callback](JS library_callback)_ **callback** The callback.
* _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ Webos.File.**mountedDevices**() : Get a list of mounted devices.
* _[Webos.File.MountPoint](JS library_file.mountpoint)_ Webos.File.**getMountData**(local) : Get a specific mount point, giving its local path.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **local** The mount point's local path.
* Webos.File.**umount**(point) : Umount a device.
 * _[Webos.File.MountPoint](JS library_file.mountpoint)_ **point** The mount point.
* Webos.File.**registerDriver**(driverName, data) : Register a new file driver.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **driverName** The driver's name.
 * _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ **data** The driver's data.
* _[Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)_ Webos.File.**getDriverData**(driverName) : Get a driver's data, giving its name.
 * _[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)_ **driverName** The driver's name.
