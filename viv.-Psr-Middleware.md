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
$app->map->middleware(function(Context $ctx) {
    // this one will be ResponseInterface
    $response = $ctx->next($ctx);
    
    return $response;
});
$app->map->middleware(new BridgeMiddleware(array(
    // list of psr7 middlewares
));
```

more on :
https://github.com/php-fig/fig-standards/blob/master/proposed/http-middleware/middleware-meta.md