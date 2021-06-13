Route tanımlamalarımızı yaparken controller dosyalarına ihtiyacımız olacaktır.
Sınıfı başlatırken ;
- paths
- namespaces
adında iki tane dizi vardır bunlar içine şunları alır;
- controller
- middleware
Bunlar ise şu şekilde kullanılır
```php
$router = new furkanmeclis\Router([
        "namespaces" => [
            "controller" => 'App\Controller\\',
            "middleware" => 'App\Middleware\\'
        ],
        "paths" => [
        "controller" => 'App/Controller/',
        "middleware" => 'App/Middleware/'
        ]
    ]);
```
Sınıfımız controller dosyasını çağırırken `/App/Controller/` altında arar.
Route tanımlaması yaparken dosya adı değil sınıf ismi yazılır.
- App/Controller/Api.php
   
   ```php
    <?php
    namespace App\Controller;
    class ApiController{
        public function home(){
            echo "merhaba";
        }
    }
    ?>
   ```
- index.php
   ```php
   $router->get('/home','ApiController@home'); // merhaba
   ```