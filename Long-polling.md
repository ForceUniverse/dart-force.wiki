You can easily use long polling as follow! This is handy when your server is not been able to activate websockets. On heroku

```dart
forceClient = new ForceClient(usePolling: true, heartbeat: 200);
```

Dart Force will use longpolling automatically on browsers that don't support websockets.

