Exedra provides an easy set up for a minimal framework, and gets you quick registry for basic components like view, session, flash, form and console.

Let's get a bit more of the framework through some quick setup.
### Bootstrap
```php
<?php
require_once __DIR__.'/vendor/autoload.php';

$app = new \Exedra\Application(__DIR__);

$app->provider->add(\Exedra\Support\Provider\Framework::class);

return $app;
```
This provider determines a simple structure for your app, and autoload the [src] path with the default namespace prefix *App\\*.
```
| .        //path.root
| app      //path.app
| ─ src    //path.src
| ─ routes //path.routes
| ─ views  //path.views
| public   //path.public
```
You may retrieve this paths, from the root path of the application.
```php
$root = $app->path;
$app = $app->path['app'];
$public = $app->path['public'];
$src = $app->path['src'];
$view = $app->path['views'];
$routes = $app->path['routes'];
```

### View
```php
$app->map->get('/')->execute(function(\Exedra\Runtime\Context $context) {
    return $context->view->create('home')->render();
});
```
Then, create a file home.php under ```app/views/```
```php
<?php
echo 'Hello World';
```

### Session and flash
Session usage
```php
$app->map['hello']->get('/hello')->execute(function(\Exedra\Runtime\Context $context) {
    $context->session->set('user', 123);
});
```
Flash usage
```php
$app->map['foo']->get('/flash-test')->execute(function(\Exedra\Runtime\Context $context) {
    $context->flash->set('message', 'Hello world');

    // redirect to route 'bar'
    return $context->redirect->route('bar');
});

$app->map['bar']->get('/flash-test-return')->execute(function(\Exedra\Runtime\Context $context) {
    return $context->flash->get('message');
})
```

### Public index
This file act as a public facing front controller of your application, which is usually located under /public/ folder, or **path.public** per configured above.
```php
<?php 
$app = require_once __DIR__.'/../app.php';

$app->dispatch();
```

### /console
Create a file named **console**, in your project root directory, or anywhere convenient to you. And require the **app.php** again.
```php
<?php
$app = require_once __DIR__.'/app.php';

$app->console($argv);
```
##### Run the console wizard on your cli
```
php console
```
##### Start Basic PHP Server
```
php console serve -p 9000
```
and it'll serve based on the configured **path.public**, with port 9000.

##### console help
```
php console /?
```
##### command specific help
```
php console routes /?
```