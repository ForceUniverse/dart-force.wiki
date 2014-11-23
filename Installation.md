Dart Force is available as a package at [pub](http://pub.dartlang.org). So, all you have to do is add it as a dependency to your app.

Create a new Dart package (manually or through Dart Editor)
Add Force as a dependency in pubspec.yaml file
    name: my_app
    dependencies:
       force: any

Run pub get to update dependencies
Create a bin directory
Create a server.dart file under the bin directory

```dart
import "package:force/force_serverside.dart";

ForceServer fs = new ForceServer();

main() {
  fs.server.use("/", (req, model) => "index");

  fs.start();
}
```

Now in the web folder you need to create a index.html page. This page will be served when you go to "/". 
Dart Force uses the mustache template engine {{}}, so when you plan to use angular or polymer, you need to change the [[delimiter]].

To run the server, create a launch configuration in Dart Editor, or use the dart command:
    $ dart bin/server.dart
    INFO: 2014-11-22 21:52:08.598: Web server is running on 'http://localhost:8080/'
    SEVERE: 2014-11-22 21:52:08.668: The 'C:\Users\joris.hermans\dart\aproducthuntdart\views\' directory was not found. - null
 
Now head over to http://127.0.0.1:8080/, and you should see your index page.