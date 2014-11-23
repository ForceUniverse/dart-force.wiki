#### Introduction ####

Dart Force is a Realtime web framework. It will make it easy to create realtime interactions applications with it.

#### How does it work? ####

##### Serverside #####

First of all you need a server to handle incoming messages and dispatch or handle this messages correctly.

```dart
import "package:force/force_serverside.dart";

ForceServer fs = new ForceServer();

main() {
  fs.server.use("/", (req, model) => "dartforcetodo");

  fs.start().then((_) {
    fs.on("add", (vme, sender) {
      fs.send("update", vme.json);
    });
  });
}
```

##### Clientside #####

The client can listen to messages:

```dart
ForceClient fc;
void main() {
  fc = new ForceClient();
  fc.connect();
  
  fc.onConnected.listen((e) {
    fc.on("update", (fme, sender) {
      querySelector("#list").appendHtml("<div>${fme.json["todo"]}</div>");
    });
  });
}
```

You can also send messages:
```dart
InputElement input = querySelector("#input");
  
var data = {"todo": input.value};
  
fc.send("add", data);
```

