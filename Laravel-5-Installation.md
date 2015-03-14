Composer is the recommended way to install this package. Add the following line to your ```composer.json``` file:

```javascript
"lucadegasperi/oauth2-server-laravel": "4.0.x@dev"
```


Then run ```composer update``` to get the package.



> **Note:** If installation fails set ```"minimum-stability": "dev"``` in your ```composer.json``` file.

Once composer has installed the package add this line of code to the ```providers``` array located in your ```config/app.php``` file:
```php
'LucaDegasperi\OAuth2Server\Storage\FluentStorageServiceProvider',
'LucaDegasperi\OAuth2Server\OAuth2ServerServiceProvider',
```

And this lines to the ```aliases``` array:
```php
'Authorizer' => 'LucaDegasperi\OAuth2Server\Facades\AuthorizerFacade',
```

Add the following line to your ```app/Http/Kernel.php``` file in the ```$middleware``` array
```php
'LucaDegasperi\OAuth2Server\Middleware\OAuthExceptionHandlerMiddleware'
```
This will catch any OAuth error and respond appropriately.

In order to make some the authorization and resource server work correctly with Laravel5, remove the ```App\Http\Middleware\VerifyCsrfToken``` line from the ```$middleware``` array and place it in the ```$routeMiddleware``` array like this: ```'csrf' => 'App\Http\Middleware\VerifyCsrfToken',```

> **Note:** remember to add the csrf middleware manually on any route where it's appropriate.

### Migrations and Configuration Publishing
Run ```php artisan vendor:publish``` to publish this package configuration and migrations. Afterwards you can edit the file ```config/oauth2.php``` to suit your needs.

> **Note:** migrations are only published, remember to run them when ready.

### Command to Create ClientID and ClientSecret

Register the command with your `app/Console/Kernel.php`

~~~
<?php namespace App\Console;

use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Foundation\Console\Kernel as ConsoleKernel;

class Kernel extends ConsoleKernel {

	protected $commands = [
		'App\Console\Commands\Inspire',
		'LucaDegasperi\OAuth2Server\Console\ClientCreatorCommand',
	];

	protected function schedule(Schedule $schedule)
	{
		$schedule->command('inspire')
				 ->hourly();
	}

}
~~~


Run migration to create required tables

~~~
php artisan oauth2-server:migrations
~~~

And then you can run a command to generate clientIDs and clientSecrets

~~~
vagrant@homestead:~/Code/resource.dev$ php artisan oauth2-server:create-client foo@foo.com
Client created successfully
Client Name: foo@foo.com
Client ID: rXRKx1DIff5i4JWp
Client Secret: VWRR2X9zowtxb676FnIVz1bA98oBKhYX
~~~