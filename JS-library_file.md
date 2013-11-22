`Webos.File` allows you to manage files & folders.

Static methods
===

* _Webos.File_ Webos.File.**get**(_string_ **file** [, _object_ **data** [, _boolean_ **disableCache** ] ] ) : get a file
 * **file** : The path to the file.
 * [**data**] : The file's data.
 * [**disableCache**] : If set to true, the file will not be stored in the cache.
* Webos.File.**load**(_string_ **path**, _Webos.Callback_ **callback**) : load a file's metadata
 * **path** : The path to the file.
 * _Webos.Callback_  **callback** : The callback.
* Webos.File.**listDir**(_string_ **path**, _Webos.Callback_ **callback**) : list files in a directory
 * **path** : The path to the directory.
 * _Webos.Callback_  **callback** : The callback.
* Webos.File.**createFile**(**path**, _Webos.Callback_ **callback**) : create an empty file.
 * **path** : the path to the new file.
 * _Webos.Callback_ **callback** : the callback.
* Webos.File.**createFolder**(**path**, _Webos.Callback_ **callback**) : create a new folder.
 * **path** : the path to the new directory.
 * _Webos.Callback_ **callback** : the callback.
* Webos.File.**copy**(**source**, **dest**, _Webos.Callback_ **callback**) : copy a file.
 * **source** : the source file.
 * **dest** : the destination file.
 * _Webos.Callback_ **callback** : the callback.
* Webos.File.**move**(**source**, **dest**, _Webos.Callback_ **callback**) : move a file.
 * **source** : the source file.
 * **dest** : the destination file.
 * _Webos.Callback_ **callback** : the callback.
* Webos.File.**search**(_object_ **options**, _Webos.Callback_ **callback**) : search files.
 * _object_ **options** : search's options. _q_ is the search query, _inDir_ is the parent directory (the user's home directory by default).
 * _Webos.Callback_ **callback** : the callback.
* _boolean_ Webos.File.**isCached**(**path**) : check if a file is in the cache.
 * **path** : the path to the file.
* Webos.File.**clearCache**( [ **path** [, _boolean_ **clearParentCache** ] ] ) : clear the cache.
 * [**path**] : if specified, only the corresponding file's cache will be cleared.
 * _boolean_ [**clearParentCache**] : if set to true, the parent's cache will also be cleared.
* _string_ Webos.File.**cleanPath**(_string_ **path**) : clean a path.
 * _string_ **path** : the path to clean.
* _string_ Webos.File.**bytesToSize**(_number_ **bytes**) : convert a size in bytes to a human-readable file size (e.g. 1024 -> 1 KiB).
 * _number_ **bytes** : the size to convert.
* Webos.File.**mount**(_Webos.File.MountPoint_ point, callback) : mount a device.
 * _Webos.File.MountPoint_ point : the mount point.
 * _Webos.Callback_ **callback** : the callback.
* _object_ Webos.File.**mountedDevices**() : get a list of mounted devices.
* _Webos.File.MountPoint_ Webos.File.**getMountData**(_string_ **local**) : get a specific mount point, giving its local path.
 * _string_ **local** : the mount point's local path.

Undocumented methods :
* Webos.File.**umount**()
* Webos.File.**registerDriver**()
* Webos.File.**getDriverData**()