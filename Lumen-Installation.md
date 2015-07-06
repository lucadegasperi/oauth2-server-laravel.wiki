Composer is the recommended way to install this package. Add the following line to your composer.json file:

```php
"lucadegasperi/oauth2-server-laravel": "~4.1@dev"
```
Then run composer update to get the package.

### Register package

In your ```bootstrap/app.php``` register service providers

```php
$app->register('LucaDegasperi\OAuth2Server\Storage\FluentStorageServiceProvider');
$app->register('LucaDegasperi\OAuth2Server\Lumen\OAuth2ServerServiceProvider');
```

... and middleware

```php
$app->middleware([
    'LucaDegasperi\OAuth2Server\Middleware\OAuthExceptionHandlerMiddleware'
]);
```

... and route middleware

```php
$app->routeMiddleware([
    'check-authorization-params' => 'LucaDegasperi\OAuth2Server\Middleware\CheckAuthCodeRequestMiddleware',
    'csrf' => 'Laravel\Lumen\Http\Middleware\VerifyCsrfToken',
    'oauth' => 'LucaDegasperi\OAuth2Server\Middleware\OAuthMiddleware',
    'oauth-owner' => 'LucaDegasperi\OAuth2Server\Middleware\OAuthOwnerMiddleware'
]);
```

### Copy config

Copy ```vendor/lucadegasperi/oauth2-server-laravel/config/oauth2.php``` to your own config folder (```config/oauth2.php``` in your project root). It has to be the correct config folder as it is registered using ```$app->configure()```.

### Migrate

Uncomment ```$app->withEloquent();``` and run ```php artisan migrate --path=vendor/lucadegasperi/oauth2-server-laravel/database/migrations```.

If you get an error saying the Config class can not be found, add ```class_alias('Illuminate\Support\Facades\Config', 'Config');``` to your ```bootstrap/app.php``` file and uncomment ```$app->withFacades();``` temporarily to import the migrations.

### Seeding

To fill the database with some examples, copy the seeds from `vendor/lucadegasperi/oauth2-server-laravel/database/seeds` to your root seed folder `database/seeds` and run it using ```php artisan db:seed```.