## Application
```Exedra\Application::__construct($dir)```

The root directory of the project.

```$app->map```

The first routing group (level) of the application

```$app->dispatch()```

Dispatch the ```ServerRequest```, execute the matched route, and send http response

## Routing
### Routing Group
```$group = $app->map;```

All of these methods returns an unnamed ```Exedra\Routing\Route```
```
$group->any($path)
$group->method(string|array $methods)
$group->get($path)
$group->post($path)
$group->put($path)
$group->delete($path)
$group->patch($path)
$group->options($path)
$group->tag($tag)
```

Create a named ```Exedra\Routing\Route```

```$group['home']```

### Route
#### Set method
Similar with group methods, except it's setting the verb on route object.
```php
$group['home']->any($path)
$group['home']->method(string|array $methods)
$group['home']->get($path)
$group['home']->post($path)
$group['home']->put($path)
$group['home']->delete($path)
$group['home']->patch($path)
$group['home']->options($path)
```
#### Attach middleware
Accept class name (string) or callable

```php
$group['admin']->middleware(\App\Middlewares\Admin::class);
$group['auth']->middleware(function(Context $context) {
    return $next
})
```
#### Set attribute
```php
$group['users']->attr('throttle', 10);
$group['contact']->attr(array(
    'foo' => 'bar'
));
```
#### Deny request dispatch for this route
```php
$group['error']->requestable(false);
```
#### Set this route as a fail/fallback route, if no route is matched in this group.
```php
$group['error']->setAsFailRoute();
```

#### Set execute handle
```
$group['me']->get('/me')->execute($executeHandlerPattern);
$group['others']->get('/others')->execute(function() {
});
```
#### Create a new group under this route
```php
$group['users']->any('/users')->group($groupHandlerPattern);
$group['articles']->any('/articles')->group(function(\Exedra\Routing\Group $group) {
    $group['article']->get('/');
    $group['post-article']->post('/');
});
```
#### Tag route
```php
$group['util']->any('/utilities')->tag('util');
$route = $group->findRouteByTag('util');
$route = $group->findByName('#util');
```