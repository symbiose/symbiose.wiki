In order to communicate with the server, the client sends requests to the server. Currently, HTTP requests and WebSocket are supported.

# Sending requests

Each app in the webos is supposed to use [built-in functions](JS-library_servercall) to communicate with the server. **Use the HTTP API only if you're building an external app**, not working in Symbiose.

## HTTP requests

* URL: `/api`
* Method: POST

## WebSockets

URL: `/api/ws`

Be careful: you'll have to use the port as set in the configuration file.

> The WebSocket server now uses [WAMP](http://wamp.ws/) (version 1). In order to be able to talk with the server, you will need [a WAMP-compatible WebSocket client](http://wamp.ws/implementations/wamp1/). To call the API, you can send a [`CALL` message](http://wamp.ws/spec/wamp1/#call_message) with call id `api.call`.

## Request data

A request must contain these fields:
* `module`: the request's module
* `action`: the request's action
* _object_ `arguments`: arguments. Must be JSON-encoded **and** URI-encoded (see [`urlencode()`](http://php.net/manual/en/function.urlencode.php) or [`encodeURIComponent()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent))

A request can contain these fields too:
* `user`: the username which will be used to execute the request
* `password`: the user's password (only if `user` is provided)

## Batch HTTP requests

Batching allows you to pass instructions for several operations in a single HTTP request.

* URL: `/api/group`
* Method: POST

Required fields:

* `groupped`: must be set to `true`
* `data`: contains a JSON-encoded array of requests

# Receiving responses

A response is a JSON-encoded string which contain these fields:
* _boolean_ `success`: true if there was no error
* _number_ `statusCode`: the response's status code (based on HTTP status codes). `200` is returned if there was no error.
* _object_ `channels`: Unix-like [standard streams](https://en.wikipedia.org/wiki/Standard_streams): object containing outputs associated with their channel number (1 for standard output, 2 for standard error).
* _string_ `out`: main channel, merges all others
* _object_ `data`: object containing plain data

# Modules

You must specify a module name in your request. Each request will be processed by a specific controller. These controllers are stored in [`/lib/ctrl/api`](https://github.com/symbiose/symbiose/tree/master/lib/ctrl/api).

If you want to call a controller named `FileController`, the module name will be `file`. If you want to call a method named `executeGetContents`, the action name will be `getContents`.

* **[applicationShortcut](HTTP-API_applicationShortcut)**: retrieve installed [applications](Create-a-launcher) & categories
* **[captcha](HTTP-API_captcha)**: get and check captchas
* **[cmd](HTTP-API_cmd)**: execute commands
* **[config](HTTP-API_config)**: manage applications configuration
* **[confitureRepository](HTTP-API_confitureRepository)**: manage [Confiture](https://github.com/emersion/confiture) repositories
* **[file](HTTP-API_file)**: manage files
* **[firefoxMarketplace](HTTP-API_firefoxMarketplace)**: manage [Firefox Marketplace](https://marketplace.firefox.com/) repository
* **[ftp](HTTP-API_ftp)**: manage FTP connections
* **[git](HTTP-API_file)**: manage [Git filesystems](Git-filesystem)
* **[localRepository](HTTP-API_localRepository)**: manage installed packages
* **[peer](HTTP-API_peer)**: manage [peers](PeerJS-server)
* **[server](HTTP-API_server)**: get data about the server
* **[terminal](HTTP-API_terminal)**: manage terminals
* **[theme](HTTP-API_theme)**: load [themes](Theming#desktop-themes)
* **[translation](HTTP-API_translation)**: get [translations](Translating) (i18n)
* **[user](HTTP-API_user)**: manage registered users
* **[userInterface](HTTP-API_userInterface)**: load [user interfaces](User-interfaces)
* **[webSocket](HTTP-API_webSocket)**: manage the [Websocket server](Websocket-server)