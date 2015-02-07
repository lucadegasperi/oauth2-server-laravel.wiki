Composer is the recommended way to install this package. Add the following line to your ```composer.json``` file:

#### Laravel 5+
```javascript
"lucadegasperi/oauth2-server-laravel": "4.*"
```

#### Laravel 4+
```javascript
"lucadegasperi/oauth2-server-laravel": "3.*"
```

***


Then run ```composer update``` to get the package.



> **Note:** If installation fails set ```"minimum-stability": "dev"``` in your ```composer.json``` file.

Once composer has installed the package add this line of code to the ```providers``` array located in your ```app/config/app.php``` file:
```php
'LucaDegasperi\OAuth2Server\Storage\FluentStorageServiceProvider',
'LucaDegasperi\OAuth2Server\OAuth2ServerServiceProvider',
```

And this lines to the ```aliases``` array:
```php
'Authorizer' => 'LucaDegasperi\OAuth2Server\Facades\AuthorizerFacade',
```

## Laravel 5+ Only
Add the following line to your ```app/Http/Kernel.php``` file in the ```$middleware``` array
```php
'LucaDegasperi\OAuth2Server\Middleware\OAuthExceptionHandlerMiddleware'
```
This will catch any OAuth error and respond appropriately.

In order to make some the authorization and resource server work correctly with Laravel5, remove the ```Test\Http\Middleware\VerifyCsrfToken``` line from the ```$middleware``` array and place it in the ```$routeMiddleware``` array like this: ```'csrf' => 'Test\Http\Middleware\VerifyCsrfToken',```

> **Note:** remember to add the csrf middleware manually on any route where it's appropriate.

### Migrations and Configuration Publishing
Run ```php artisan vendor:publish``` to publish this package configuration and migrations. Afterwards you can edit the file ```config/oauth2.php``` to suit your needs.

> **Note:** migrations are only published, remember to run them when ready.


## Laravel 4+ Only

### Configuration Publishing
In order to customize the behavior of this package, a configuration file to publish is provided to you.

```
php artisan config:publish lucadegasperi/oauth2-server-laravel
```

Afterwards you can edit the file ```app/config/packages/lucadegasperi/oauth2-server-laravel/oauth2.php``` to suit your needs. A description of the configuration fields is [described here](https://github.com/lucadegasperi/oauth2-server-laravel/wiki/Configuration-Options).

### Migrations

This package comes with all the database tables you need to run a full featured OAuth 2.0 server. Run the migrations command to get them into your application installation

```
php artisan oauth2-server:migrations
```

### Sample Controller

To make your life easier, this package comes with a sample controller you can use to get started with your OAuth 2.0 Server. The ```controller``` command will publish the controller into your ```app/controllers``` directory.

```
php artisan oauth2-server:controller
```
***
[&larr; Terminology](https://github.com/lucadegasperi/oauth2-server-laravel/wiki/Terminology) | [Configuration &rarr;](https://github.com/lucadegasperi/oauth2-server-laravel/wiki/Configuration-Options)