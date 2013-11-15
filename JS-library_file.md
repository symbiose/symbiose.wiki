`Webos.File` allows you to manage files & folders.

Static methods
===

* _Webos.File_ Webos.File.**get**(_string_ **file** [, _object_ **data** [, _boolean_ **disableCache** ] ] ) : get a file
 * file : The path to the file.
 * [data] : The file's data.
 * [disableCache] : If set to true, the file will not be stored in the cache.
* Webos.File.**load**(_string_ **path**, _Webos.Callback_ **callback**) : load a file's metadata
 * path : The path to the file.
 * callback : The callback.
* Webos.File.**listDir**(_string_ **path**, _Webos.Callback_ **callback**) : list files in a directory
 * path : The path to the directory.
 * callback : The callback.

Undocumented methods:
* Webos.File.**createFile**()
* Webos.File.**createFolder**()
* Webos.File.**copy**()
* Webos.File.**move**()
* Webos.File.**search**()
* Webos.File.**isCached**()
* Webos.File.**clearCache**()
* Webos.File.**cleanPath**()
* Webos.File.**bytesToSize**()
* Webos.File.**mount**()
* Webos.File.**mountedDevices**()
* Webos.File.**getMountData**()
* Webos.File.**umount**()
* Webos.File.**registerDriver**()
* Webos.File.**getDriverData**()