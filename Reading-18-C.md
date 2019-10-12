# Socket.io Namespace & Rooms

## Rooms & Namespaces

### Namespaces: 

Ability to assign different endpoints or paths to sockets. Helps minimize number of TCP connections and introduces separation of concerns by adding separation between communication channels.  

* Creating namespaces on server and client sides: 

`const serverSide = io.of('/my-namespace');`

`const clientSide = io('my-namespace');`

### Rooms:

Channels within a namespace that sockets can `join` and `leave`. Sockets default to a room based on their `Socket#id`.

* Joining room and broadcasting/emitting: 

```
io.on('connection', function(socket){
  socket.join('my room');
});
```

`io.to('my room').emit('my event');
`