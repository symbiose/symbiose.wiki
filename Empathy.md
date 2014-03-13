** Empathy** is a messaging and conferencing app.

# API specification

Intialize a new Peerjs connection:
```js
var conn = Empathy.Peerjs.create();
```

## Basic API

* **conn.connect**() - begin connection
* **conn.disconnect**() - disconnect
* **conn.listContacts**() - list all contacts
* **conn.getContactPicture**(username) - get a contact's picture

## Messaging interface

* **conn.sendMessage**(msg) - send a message

## Calling interface

* **conn.call**(call) - begin a new call