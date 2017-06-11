Double-pass signature psr7 http messages middleware bridge
### Through middleware bridge
```php
use Exedra\Support\Psr7\BridgeMiddleware;

$app->map->middleware(new BridgeMiddleware(array(
    // list of psr7 middlewares
));
```
The previous middleware must however be aware that the signature call of the psr7 middlewares returns the ResponseInterface.
Although in exedra, you're free to return whether a string or the response object itself.

For example :
```php
$app->map->middleware(function(Context $context) {
    // this one will be Response object
    $response = $context->next($context);
    
    return $response;
});
$app->map->middleware(new BridgeMiddleware(array(
    // list of psr7 middlewares
));
```

## Examples
Example using some double-pass middlewares
https://github.com/Lansoweb/LosRateLimit

```php
$app->map->middleware(new BridgeMiddleware(
    new LosMiddleware\RateLimit\RateLimit(new \LosMiddleware\RateLimit\Storage\FileStorage(), array())
));
```
Another example
https://github.com/oscarotero/psr7-middlewares#csrf
```php
use Exedra\Http\Stream;
use Psr7Middlewares\Middleware;

//(Required only if Zend\Diactoros\Stream is not detected)
Middleware::setStreamFactory(function ($file, $mode) {
    return new Stream($file, $mode);
});

$app->map->middleware(new BridgeMiddleware(array(
    Middleware::PhpSession(),
    Middleware::ClientIp(),
    Middleware::Csrf()->autoInsert(),
    Middleware::debugBar()
)));

$app->map->any('/')->execute(function(\Exedra\Runtime\Context $context) {
    return '<html><head></head><body><form method="post"><input type="text" /></form></body></html>';
});
```

more on :
https://github.com/php-fig/fig-standards/blob/master/proposed/http-middleware/middleware-meta.md