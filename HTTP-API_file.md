The module `file` manages files.

# Actions

## `getContents`

Get a file's contents.

Permission required: `file.read`

If the specified file is a directory, its content is returned as an object associating file paths to [their metadata](#wiki-file). Otherwise, the file's contents is returned via _stdout_ (standard output).

Errors:
* **404**: file not found.

## `getAsBinary`

Get a file's contents, encoded in base64.

See [`getContents`](#wiki-getContents) for permissions, returned data and errors.

## `getMinified`

Get a file's contents, minified.

> This action is deprecated. Do not use!

## `getData`

Get a file's metadata.

Permission required: `file.read`

Returned data: the [file's metadata](#wiki-file).

Errors:
* **404**: file not found.

# Data models

## `file`

* `path`: the file path (e.g. `~/Desktop/myfile.txt`)
* `basename`: the file basename (e.g. `myfile.txt`)
* `realpath`: the file direct path, relative to the current browser location (e.g. `home/demo/Desktop/myfile.txt`)
* `download_url`: the file download URL
* `dirname`: the file dirname (e.g. `~/Desktop`)
* _Number_ `atime`: the file's last acces timestamp
* _Number_ `mtime`: the file's last modification timestamp
* _Number_ `size`: the file's size. If it's a directory, the number of contained files, otherwise the file's size in bytes.
* _Boolean_ `is_dir`: true if the file is a directory, false otherwise
* `mime_type`: the file's MIME type

If the file is a directory:
* `mime_type`: the file's MIME type
* ...