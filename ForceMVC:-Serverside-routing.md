Under the hood you can use serverside routing of ForceMVC.

	forceServer.server.use('/', (req, model) {
               return 'index';
        }, method: 'GET');

You can find more info about this at github project page of [ForceMVC](https://github.com/ForceUniverse/dart-forcemvc)