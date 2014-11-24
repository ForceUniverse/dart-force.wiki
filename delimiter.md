When you want to use Angular or Polymer in your Force project you need to change the {{ mustache delimiter, polymer and angular are using this too!

You can do this by the following code:

```dart
if (fs.server.viewRender is MustacheRender) {
    MustacheRender mustacheRender = fs.server.viewRender;
    mustacheRender.delimiter = new Delimiter('[[', ']]');
}
```

See this in action [here](https://github.com/jorishermans/angular-force-example/blob/master/bin/server.dart)!