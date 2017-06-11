#### Chainable routing
```php
// global middleware
$app->map->middleware(function($context)
{
    return $context->next($context);
});

// or specify by class name
$app->map->middleware(\App\Middleware\All::CLASS);

$app->map['index']->get('/')
    ->execute(function(Context $context) {
    });

$app->map['contact-us']
    ->method(['GET', 'POST'])
    ->path('/contact-us')
    ->execute(function() {
    });

$app->map['api']->any('/api')->middleware(\App\Middleware\Api::CLASS)->group(function($api)
{
    // or inversely, you can register the middleware into the current route, through this group.
    $api->middleware(\App\Middleware\ApiAuth::CLASS);
    
    $api->any('/users')->group(function($users)
    {
        // create new user
        // POST /api/users
        $users->post('/')->execute(function($context)
        {
            
        });
        
        // GET /api/users/:id
        $users->get('/:id')->execute(function($context)
        {
            return $context->param('id');
        });
    });
    
    $api->any('/channels')->group(function($channels)
    {
        // create new channel
        // POST /api/channels
        $channels->post('/')->execute(function($context)
        {
            
        });
        
        // GET /api/channels
        $channels->get('/')->execute(function($context)
        {
        
        });
        
        $channels->any('/:id')->group(function($channel)
        {
            // GET /api/channels/:id
            $channel->get('/')->execute(function()
            {
                
            });
            
            // POST /api/channels/:id/join
            $channel->post('/join')->execute(function()
            {
            
            });
        });
    });
});

return $app;
```

#### Array of routing
```php
$app->map->addRoutes(array(
    'book' => array(
        'path' => '/books',
        'subroutes' => array(
            'list' => array(
                'method' => 'GET',
                'path' => '/',
                'execute' => 'controller=Book@List',
            'view' => array(
                'method' => 'GET',
                'path' => '/:id',
                'execute' => 'controller=Book@View'
                )
            )
        )
    )
));
```