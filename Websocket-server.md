A PHP Websocket server is included in Symbiose, with several endpoints:
* An API endpoint to send almost all data through Websockets
* A [PeerJS server](PeerJS server)
* A normal HTTP server: you can browse directly to your server's URL in order to use Symbiose. Thus, when using the Websocket server, you don't need an additional port with another web server for normal HTTP requests.

# Starting the server

You can start the Websocket server either automatically or manually.

## Start the server automatically

Requirements: an Unix-like OS, with `nohup` and `kill` available.

Go to _System preferences > WebSocket server > Configuration_. Here you can change some settings such as the server port, and you can start the server.