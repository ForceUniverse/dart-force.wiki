With the clientside DB API you can manage collections of data from the client.

### client

On the client you need to subscribe yourself to a collection.

```dart
ForceClient forceClient;
ViewCollection hunts;
  
HuntController() {
    forceClient = new ForceClient();
    forceClient.connect();
        
    forceClient.onConnected.listen((ConnectEvent ce) {
        hunts = forceClient.subscribing("hunters", new Cargo(MODE: CargoMode.LOCAL));
    });
}
```

ViewCollection is an iterable list and can be very useful in combination with angular or polymer.

See below an example of an angular template.

```html
<div class="pure-g" ng-repeat="hunt in hunts">
     <a class="title" target="_blank" href="{{hunt.value.url}}">
          {{hunt.value.name}}
     </a> 
</div>
```

You can add data to the ViewCollection object.
In the example below 'hunts' is an instance of ViewCollection.
```dart
var hunt = new Hunt.fromJson(value);
hunt.point += 1;
      
hunts.update(key, hunt);
```

You can also remove an item from the ViewCollection object.
```dart
hunts.remove(key);
```


You can already take a look at this [project](https://github.com/jorishermans/aproducthuntdart) and give us feedback. 