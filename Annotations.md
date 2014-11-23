On the server you can use @Receiver on a method to define that this is a receiver method.
It is the same as forceServer.on("play", (e, sendable) { 
```dart
	@Receiver("play") 
  	void onGamePlay(ForceMessageEvent vme, Sender sender) {
```
You can register this class with the register method of a ForceServer object.
```dart
	forceServer.register(new GameReceiver());
```	
You can also annotate a class with the @Receivable annotation, so the system can pick up this class and automatically register these classes.

In the @Receivable classes you can also use:

@NewConnection : when a new socket connection is established
```dart
	@NewConnection
	void connection(socketId, Socket socket) {
		print("new connection created for $socketId");
	}
```
@ClosedConnection : when a socket connection is been closed
```dart
	@ClosedConnection
	void closedConnection(socketId, Socket socket) {
		print("connection closed for $socketId");
	}
```

It could look like this:

```dart
part of dart_force_todo;

@Receivable
class JustAReceiver {
  
  @NewConnection
  void connection(socketId, ForceSocket socket) {
    print("new connection created for $socketId");
  }
  
  @Receiver("help")
  void help(fme, sender) {
    sender.send("options", {"values": ["a", "b", "c"]});
    
    // do more with this!
  }
  
  @ClosedConnection
  void closedConnection(socketId, ForceSocket socket) {
     print("connection closed for $socketId");
  }
}
```