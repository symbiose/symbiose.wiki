A library to manage files.

Since [1.0alpha1](../releases/tag/1.0alpha1).

# Static methods

* Webos.File.**get**(_String|Webos.File_ **file**, _Object_ **[data]**, _Boolean_ **[disableCache]**) : Get a file.
 * _String|Webos.File_ **file** The path to the file.
 * _Object_ **[data]** The file's data.
 * _Boolean_ **[disableCache]** If set to true, the file will not be stored in the cache.
* Webos.File.**load**(_String|Webos.File_ **path**, _Webos.Callback_ **callback**) : Load a file's metadata.
 * _String|Webos.File_ **path** The path to the file.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**listDir**(_String|Webos.File_ **path**, _Webos.Callback_ **callback**) : List a directory's files.
 * _String|Webos.File_ **path** The path to the directory.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**createFile**(_String|Webos.File_ **path**, _Webos.Callback_ **callback**) : Create an empty file.
 * _String|Webos.File_ **path** The path to the new file.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**createFolder**(_String|Webos.File_ **path**, _Webos.Callback_ **callback**) : Create a new folder.
 * _String|Webos.File_ **path** The path to the new folder.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**copy**(_Webos.File|String_ **source**, _Webos.File|String_ **dest**, _Webos.Callback_ **callback**) : Copy a file.
 * _Webos.File|String_ **source** The source file.
 * _Webos.File|String_ **dest** The destination file.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**move**(_Webos.File|String_ **source**, _Webos.File|String_ **dest**, _Webos.Callback_ **callback**) : Move a file.
 * _Webos.File|String_ **source** The source file.
 * _Webos.File|String_ **dest** The destination file.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**SearchResultItem**(_object_ **data**, _String|Webos.File_ **file**) : A search result item.
 * _object_ **data** The result data.
 * _String|Webos.File_ **file** The file.
* _Webos.Operation_ Webos.File.**search**(_object_ **options**, _Webos.Callback_ **callback**) : Search files.
 * _object_ **options** Search's options.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**isCached**(_String|Webos.File_ **path**) : Check if a file is in the cache.
 * _String|Webos.File_ **path** The path to the file.
* Webos.File.**clearCache**(_String|Webos.File_ **[path]**, _Boolean_ **[clearParentCache]**) : Clear the cache.
 * _String|Webos.File_ **[path]** If specified, only the corresponding file's cache will be cleared.
 * _Boolean_ **[clearParentCache]** If set to true, the parent's cache will also be cleared.
* Webos.File.**cleanPath**(_String_ **path**) : Clean a path.
 * _String_ **path** The path to clean.
* Webos.File.**bytesToSize**(_Number_ **bytes**) : Convert a size in bytes to a human-readable file size (e.g. 1024 -> 1 Kio).
 * _Number_ **bytes** The size to convert.
* Webos.File.**mount**(_Webos.File.MountPoint_ **point**, _Webos.Callback_ **callback**) : Mount a device.
 * _Webos.File.MountPoint_ **point** The mount point.
 * _Webos.Callback_ **callback** The callback.
* Webos.File.**mountedDevices**() : Get a list of mounted devices.
* Webos.File.**getMountData**(_String_ **local**) : Get a specific mount point, giving its local path.
 * _String_ **local** The mount point's local path.
* Webos.File.**umount**(_Webos.File.MountPoint_ **point**) : Umount a device.
 * _Webos.File.MountPoint_ **point** The mount point.
* Webos.File.**registerDriver**(_String_ **driverName**, _Object_ **data**) : Register a new file driver.
 * _String_ **driverName** The driver's name.
 * _Object_ **data** The driver's data.
* Webos.File.**getDriverData**(_String_ **driverName**) : Get a driver's data, giving its name.
 * _String_ **driverName** The driver's name.
