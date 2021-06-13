## Bu sınıf 4 istek metodunu destekliyor.
- GET
- POST
- PUT
- DELETE
---
### Örnek kullanım
```php
<?php
    require './vendor/autoload.php';
    $router = new furkanmeclis\Router([
        "namespaces" => [
            "controller" => 'App\Controller\\',
            "middleware" => 'App\Middleware\\'
        ],
        "paths" => [
        "controller" => 'App/Controller/',
        "middleware" => 'App/Middleware/'
        ],
        "error" => [
            "controller" => "Home",
            "method" => "error"
        ],
        "language" => [
            "default_language" => "tr",
            "router_file_url" => "/router.json"
        ]
    ]);

    $router->get('/api/users','ApiController@users');

    $router->post('/api/adduser','ApiController@adduser');
    
    $router->put('/api/updateuser','ApiController@updateuser');

    $router->delete('/api/deleteuser','ApiController@deleteuser');

?>
```