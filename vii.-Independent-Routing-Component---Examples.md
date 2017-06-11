The routing component for Exedra can also be used independently, as all it cares is the Psr7 ServerRequest interface. This example uses ServerRequest by GuzzleHttp\Psr7 package.

```php
use Exedra\Routing\Group;
use \GuzzleHttp\Psr7\ServerRequest;

$routingFactory = new \Exedra\Routing\Factory;

$router = $routingFactory->createGroup();

$router->addExecuteHandler('execute', \Exedra\Routing\ExecuteHandlers\ClosureHandler::class);

// a simple routing, and some middleware
$router->middleware(function(ServerRequest $request, $next) {
    return $next($request);
});

$router['hello']->any('/hello')->group(function(Group $group) {
    $group['world']->any('/world')->execute(function() {
        return 'hello world';
    });
});

// dispatch the guzzle ServerRequest
$finding = $router->findByRequest($request = ServerRequest::fromGlobals());

if(!$finding->isSuccess())
    throw new \Exception('Oops, couldn\'t match any page.');

$callStack = $finding->getCallStack();

echo $callStack->next($request, $callStack->getNextCaller());
```

The ```Exedra\Routing\Finding``` is an object that encapsulate the matching result of the find method. The ```Exedra\Routing\CallStack``` object holds all the calls information of the matched result. This includes all middlewares and the execute handle.

The method ```CallStack::getNextCaller()```, actually is just a utility method, to get the ```\Closure``` for calling the next callable in the stack. You can always write your own $next if you want. Check the code for example.