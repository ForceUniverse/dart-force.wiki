#### Introduction ####

Dart Force is a Realtime web framework. It will make it easy to create realtime interactions applications with it.

#### How does it work? ####

First of all you need a server to handle incoming messages and dispatch or handle this messages correctly.

`ForceServer fs = new ForceServer();
  
  fs.setupConsoleLog();
  
  fs.server.use("/", (req, model) => "dartforcetodo");

  fs.start().then((_) {
    fs.on("add", (vme, sender) {
          fs.send("update", vme.json);
      });
  });`
