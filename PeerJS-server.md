A [PeerJS](http://peerjs.com/) server implementation in PHP is currently in development in Symbiose. The PeerJS server runs alongside the WebSocket server, on the same port.

# PeerJS implementation

This implementation is based on the original PeerJS server : https://github.com/peers/peerjs-server. You can see the source code on the branch [`feat-empathy`](https://github.com/symbiose/symbiose/tree/feat-empathy).

Some features are not implemented yet, such as HTTP streaming.

# Server-to-server communication

![PeerJS server-to-server communication](http://symbiose.fr.cr/site/public/img/static/diagrams/peerjs-server.svg)

In order to allow two users connected on two different servers to talk, the PeerJS server implementation supports server-to-server communication.

By example, a user Bob is connected on `webos.bob.com` and wants to talk with Alice on the server `webos.symbiose.fr.cr`. Bob can start a new chat session with `alice@webos.symbiose.fr.cr:9000/peerjs`, assuming 9000 is the port on which the WebSocket server runs.